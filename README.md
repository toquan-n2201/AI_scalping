import json
import time
import os
import threading
import pandas as pd
import numpy as np
import logging
import sys
import traceback
from sklearn.preprocessing import MinMaxScaler
from datetime import datetime, timedelta
from collections import defaultdict, deque
import warnings
warnings.filterwarnings('ignore')

# ==============================================================================
# 0. ENHANCED MOCK MT5 CONNECTOR
# ==============================================================================

class EnhancedMockMT5Connector:
    ORDER_TYPE_BUY = 0
    ORDER_TYPE_SELL = 1
    OP_BUY = 0
    OP_SELL = 1
    
    def __init__(self):
        self.connected = False
        self.open_trades = {}
        self.trade_history = []
        self.account_balance = 10000.0
        self.account_equity = 10000.0
        self.symbol_prices = {
            'XAUUSD': 2000.0,
            'BTCUSD': 60000.0,
            'EURUSD': 1.10000,
            'GBPUSD': 1.30000,
            'USDJPY': 150.00,
            'US30': 35000.0,
        }
        self.margin_per_lot = 1000
        self.next_ticket = 100000
        self.spread_history = {}
        self.slippage_factor = 0.0001
        self.commission_per_lot = 0.5  # $0.5 per lot
        
        # Thêm volume và volatility simulation
        self.market_hours = {
            'active': True,
            'session_start': datetime.now().replace(hour=0, minute=0, second=0),
            'session_end': datetime.now().replace(hour=23, minute=59, second=59)
        }
        
    def connect(self, **kwargs):
        self.connected = True
        print("✅ Kết nối MT5 ENHANCED MOCK thành công!")
        return True
        
    def disconnect(self):
        self.connected = False
        print("🔌 Đã ngắt kết nối MT5")
        
    def get_rates(self, symbol, timeframe=None, count=100):
        """Lấy dữ liệu giá với volume và volatility thực tế hơn"""
        np.random.seed(int(time.time() * 1000) % 10000)
        data = []
        base_price = self.symbol_prices.get(symbol, 1.0)
        
        # Market volatility simulation
        current_hour = datetime.now().hour
        if 0 <= current_hour < 5:  # Asian session
            volatility_multiplier = 0.7
            volume_multiplier = 0.6
        elif 5 <= current_hour < 13:  # European session
            volatility_multiplier = 1.0
            volume_multiplier = 1.0
        elif 13 <= current_hour < 21:  # US session
            volatility_multiplier = 1.2
            volume_multiplier = 1.3
        else:  # Night
            volatility_multiplier = 0.5
            volume_multiplier = 0.4
            
        # Symbol-specific volatility
        if 'XAU' in symbol:
            base_volatility = 3.0
            base_volume = 500
        elif 'BTC' in symbol:
            base_volatility = 200.0
            base_volume = 300
        elif 'USD' in symbol and 'JPY' not in symbol:
            base_volatility = 0.5
            base_volume = 1000
        else:
            base_volatility = 0.8
            base_volume = 800
            
        volatility = base_volatility * volatility_multiplier
        
        for i in range(count):
            # Trend với mean reversion
            trend = np.random.choice([-0.0002, 0, 0.0002], p=[0.3, 0.4, 0.3]) * volatility
            
            # Thêm momentum nếu có xu hướng mạnh
            if i > 10 and abs(trend) > volatility * 0.00015:
                momentum = trend * 0.3
                trend += momentum
                
            base_price += trend
            
            # Giới hạn biến động
            base_price = max(base_price * 0.8, min(base_price * 1.2, base_price))
            
            # Tạo nến OHLC
            open_p = base_price
            high = open_p + abs(np.random.normal(0, 0.0002 * volatility))
            low = open_p - abs(np.random.normal(0, 0.0002 * volatility))
            
            # Đảm bảo high > low
            if high <= low:
                high = low + 0.0001
                
            close = np.random.uniform(low, high)
            
            # Volume với pattern
            base_vol = base_volume * volume_multiplier
            if i > 0 and abs(close - data[-1][3]) > volatility * 0.0003:
                volume = int(base_vol * np.random.uniform(1.2, 2.0))
            else:
                volume = int(base_vol * np.random.uniform(0.8, 1.2))
                
            data.append([open_p, high, low, close, volume])
            
            # Cập nhật base price cho nến tiếp theo
            base_price = close
            
        self.symbol_prices[symbol] = base_price
        df = pd.DataFrame(data, columns=['open', 'high', 'low', 'close', 'tick_volume'])
        df['time'] = pd.date_range(end=datetime.now(), periods=len(df), freq='1min')
        return df

    def get_account_info(self):
        margin_used = sum(t['volume'] * self.margin_per_lot for t in self.open_trades.values())
        floating_profit = sum(t.get('current_profit', 0) for t in self.open_trades.values())
        self.account_equity = self.account_balance + floating_profit
        
        return {
            'login': 'DEMO_MOCK_ENHANCED',
            'balance': self.account_balance,
            'equity': self.account_equity,
            'margin': margin_used,
            'free_margin': self.account_balance - margin_used,
            'margin_level': (self.account_equity / margin_used * 100) if margin_used > 0 else 0,
            'currency': 'USD',
            'leverage': 100
        }
        
    def get_symbols_on_chart(self):
        return list(self.symbol_prices.keys())
        
    def get_symbol_info(self, symbol):
        base_price = self.symbol_prices.get(symbol, 1.0)
        
        # Symbol-specific settings
        if 'XAU' in symbol:
            point = 0.01
            tick_value = 1.0
            min_lot = 0.01
            max_lot = 100.0
        elif 'BTC' in symbol:
            point = 1.0
            tick_value = 1.0
            min_lot = 0.001
            max_lot = 10.0
        elif 'JPY' in symbol:
            point = 0.001
            tick_value = 0.9
            min_lot = 0.01
            max_lot = 100.0
        else:
            point = 0.00001
            tick_value = 10.0
            min_lot = 0.01
            max_lot = 100.0
            
        # Dynamic spread simulation
        if symbol not in self.spread_history:
            self.spread_history[symbol] = deque(maxlen=100)
            
        # Spread changes based on volatility
        current_hour = datetime.now().hour
        spread_multiplier = 1.0
        
        if 5 <= current_hour < 13:  # European session
            spread_multiplier = np.random.uniform(0.8, 1.2)
        elif 13 <= current_hour < 21:  # US session
            spread_multiplier = np.random.uniform(1.0, 1.5)
        elif 21 <= current_hour < 24 or 0 <= current_hour < 5:  # Asian session
            spread_multiplier = np.random.uniform(1.5, 2.5)
            
        spread = point * 5 * spread_multiplier
        self.spread_history[symbol].append(spread)
        
        # Slippage simulation
        slippage = np.random.normal(0, self.slippage_factor * point)
        
        return {
            'ask': round(base_price + spread/2 + slippage, 5),
            'bid': round(base_price - spread/2 + slippage, 5),
            'point': point,
            'tick_value': tick_value,
            'spread': spread,
            'min_lot': min_lot,
            'max_lot': max_lot,
            'digits': 2 if 'XAU' in symbol else (0 if 'BTC' in symbol else 5),
            'trade_allowed': True
        }

    def place_order(self, symbol, order_type, volume, sl=0, tp=0, comment=""):
        ticket = self.next_ticket
        self.next_ticket += 1
        info = self.get_symbol_info(symbol)
        
        # Check if trading is allowed
        if not info['trade_allowed']:
            return {'retcode': 10004, 'deal': 0, 'comment': 'Trading not allowed'}
            
        # Check volume limits
        if volume < info['min_lot'] or volume > info['max_lot']:
            return {'retcode': 10015, 'deal': 0, 'comment': 'Invalid volume'}
            
        # Entry price with slippage
        if order_type == self.ORDER_TYPE_BUY:
            entry_price = info['ask']
        else:
            entry_price = info['bid']
            
        # Deduct commission
        commission = volume * self.commission_per_lot
        self.account_balance -= commission
        
        self.open_trades[ticket] = {
            'symbol': symbol,
            'order_type': "BUY" if order_type == self.ORDER_TYPE_BUY else "SELL",
            'volume': volume,
            'entry_price': entry_price,
            'entry_time': time.time(),
            'ticket': ticket,
            'sl': sl,
            'tp': tp,
            'current_profit': 0.0,
            'initial_entry_price': entry_price,
            'commission': commission,
            'comment': comment or f"AUTO_HEDGE_{symbol}"
        }
        
        # Log trade
        self.trade_history.append({
            'ticket': ticket,
            'action': 'OPEN',
            'symbol': symbol,
            'type': 'BUY' if order_type == self.ORDER_TYPE_BUY else 'SELL',
            'volume': volume,
            'price': entry_price,
            'sl': sl,
            'tp': tp,
            'commission': commission,
            'time': datetime.now().isoformat()
        })
        
        return {'retcode': 10009, 'deal': ticket, 'comment': 'Order placed successfully'}

    def modify_order(self, ticket, sl=None, tp=None):
        if ticket in self.open_trades:
            if sl is not None:
                self.open_trades[ticket]['sl'] = sl
            if tp is not None:
                self.open_trades[ticket]['tp'] = tp
                
            # Log modification
            self.trade_history.append({
                'ticket': ticket,
                'action': 'MODIFY',
                'sl': sl,
                'tp': tp,
                'time': datetime.now().isoformat()
            })
            
            return True
        return False

    def get_open_positions(self, symbol=None):
        # Update P&L and check SL/TP
        trades_to_close = []
        
        for ticket, position in list(self.open_trades.items()):
            symbol_info = self.get_symbol_info(position['symbol'])
            
            # Calculate current profit
            current_price = symbol_info['bid'] if position['order_type'] == "BUY" else symbol_info['ask']
            position['current_profit'] = calculate_profit_loss(
                position['entry_price'], current_price, 
                position['order_type'], position['volume'],
                symbol_info['point'], symbol_info['tick_value']
            )
            
            # Check hard SL/TP
            if position['sl'] != 0.0:
                sl_triggered = (position['order_type'] == "BUY" and current_price <= position['sl']) or \
                               (position['order_type'] == "SELL" and current_price >= position['sl'])
                if sl_triggered:
                    trades_to_close.append((ticket, position['current_profit'], 'SL'))
                    
            if position['tp'] != 0.0:
                tp_triggered = (position['order_type'] == "BUY" and current_price >= position['tp']) or \
                               (position['order_type'] == "SELL" and current_price <= position['tp'])
                if tp_triggered:
                    trades_to_close.append((ticket, position['current_profit'], 'TP'))
        
        # Close triggered trades
        for ticket, profit, reason in trades_to_close:
            self.close_position(ticket, profit, reason)
            
        positions = list(self.open_trades.values())
        if symbol:
            return [p for p in positions if p.get('symbol') == symbol]
        return positions
    
    def close_position(self, ticket, profit_loss=0, reason="MANUAL"):
        if ticket in self.open_trades:
            position = self.open_trades[ticket]
            self.account_balance += profit_loss
            
            # Log closing
            self.trade_history.append({
                'ticket': ticket,
                'action': 'CLOSE',
                'symbol': position['symbol'],
                'profit_loss': profit_loss,
                'reason': reason,
                'time': datetime.now().isoformat()
            })
            
            del self.open_trades[ticket]
            return True
        return False

    def get_position_summary(self):
        """Get summary of all positions"""
        summary = {}
        for position in self.open_trades.values():
            symbol = position['symbol']
            if symbol not in summary:
                summary[symbol] = {
                    'count': 0,
                    'total_volume': 0,
                    'total_profit': 0,
                    'buy_count': 0,
                    'sell_count': 0
                }
            
            summary[symbol]['count'] += 1
            summary[symbol]['total_volume'] += position['volume']
            summary[symbol]['total_profit'] += position.get('current_profit', 0)
            
            if position['order_type'] == 'BUY':
                summary[symbol]['buy_count'] += 1
            else:
                summary[symbol]['sell_count'] += 1
                
        return summary

# ==============================================================================
# 1. ADVANCED LOGGING SYSTEM
# ==============================================================================

class EnhancedLogger:
    _instance = None
    
    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            cls._instance.initialize()
        return cls._instance
    
    def initialize(self):
        self.loggers = {}
        self.trade_logs = []
        
        # Create logs directory
        os.makedirs("logs", exist_ok=True)
        os.makedirs("logs/trades", exist_ok=True)
        
    def get_logger(self, name, level=logging.INFO):
        if name not in self.loggers:
            logger = logging.getLogger(name)
            logger.setLevel(level)
            
            # Console handler
            console_handler = logging.StreamHandler()
            console_format = logging.Formatter('%(asctime)s - %(name)s - %(levelname)s - %(message)s')
            console_handler.setFormatter(console_format)
            logger.addHandler(console_handler)
            
            # File handler
            log_file = f"logs/{name}_{datetime.now().strftime('%Y%m%d')}.log"
            file_handler = logging.FileHandler(log_file, encoding='utf-8')
            file_format = logging.Formatter('%(asctime)s - %(name)s - %(levelname)s - %(message)s')
            file_handler.setFormatter(file_format)
            logger.addHandler(file_handler)
            
            self.loggers[name] = logger
            
        return self.loggers[name]
    
    def log_trade_action(self, action_type, symbol, details):
        """Log detailed trade actions"""
        timestamp = datetime.now().isoformat()
        log_entry = {
            'timestamp': timestamp,
            'action': action_type,
            'symbol': symbol,
            'details': details
        }
        
        self.trade_logs.append(log_entry)
        
        # Save to daily trade log
        trade_log_file = f"logs/trades/trades_{datetime.now().strftime('%Y%m%d')}.json"
        try:
            with open(trade_log_file, 'a') as f:
                f.write(json.dumps(log_entry, ensure_ascii=False) + '\n')
        except Exception as e:
            print(f"Error saving trade log: {e}")
            
        return log_entry
    
    def get_trade_statistics(self):
        """Get statistics from trade logs"""
        if not self.trade_logs:
            return {}
            
        df = pd.DataFrame(self.trade_logs)
        stats = {
            'total_actions': len(df),
            'open_actions': len(df[df['action'] == 'OPEN']),
            'close_actions': len(df[df['action'] == 'CLOSE']),
            'modify_actions': len(df[df['action'] == 'MODIFY']),
            'symbol_distribution': df['symbol'].value_counts().to_dict()
        }
        
        return stats

# ==============================================================================
# 2. RISK MANAGEMENT SYSTEM
# ==============================================================================

class RiskManager:
    def __init__(self, initial_balance, config=None):
        self.initial_balance = initial_balance
        self.current_balance = initial_balance
        self.config = config or {
            'max_risk_per_trade': 0.02,  # 2% per trade
            'max_daily_loss': 0.05,  # 5% daily loss limit
            'max_concurrent_trades': 3,
            'max_lot_per_symbol': 5.0,
            'min_balance_for_trading': 1000.0
        }
        
        self.daily_pnl = 0
        self.trade_history = []
        self.daily_trades = []
        self.start_of_day = datetime.now().replace(hour=0, minute=0, second=0)
        
    def calculate_position_size(self, symbol, entry_price, stop_loss_pips, account_percentage=None):
        """Calculate position size based on risk management"""
        if account_percentage is None:
            account_percentage = self.config['max_risk_per_trade']
            
        risk_amount = self.current_balance * account_percentage
        
        # Symbol-specific pip values
        if 'XAU' in symbol:
            pip_value = 1.0  # $1 per pip per standard lot
        elif 'BTC' in symbol:
            pip_value = 1.0  # Adjust for crypto
        elif 'JPY' in symbol:
            pip_value = 0.9  # For JPY pairs
        else:
            pip_value = 10.0  # For other forex pairs
            
        if stop_loss_pips <= 0:
            stop_loss_pips = 20  # Default stop loss
            
        risk_per_pip = risk_amount / stop_loss_pips
        lots = risk_per_pip / pip_value
        
        # Apply limits
        max_lots = min(
            self.config['max_lot_per_symbol'],
            self.current_balance / 1000  # Not more than 1/1000 of balance
        )
        
        # Minimum lot size
        min_lot = 0.01 if 'XAU' in symbol else 0.001 if 'BTC' in symbol else 0.01
        
        return max(min_lot, min(lots, max_lots))
    
    def can_open_trade(self, symbol, current_positions):
        """Check if we can open a new trade"""
        # Check daily loss limit
        daily_loss_limit = self.initial_balance * self.config['max_daily_loss']
        if self.daily_pnl < -daily_loss_limit:
            return False, "Daily loss limit reached"
            
        # Check minimum balance
        if self.current_balance < self.config['min_balance_for_trading']:
            return False, "Insufficient balance"
            
        # Check concurrent trades
        if len(current_positions) >= self.config['max_concurrent_trades']:
            return False, "Max concurrent trades reached"
            
        # Check trades per symbol today
        symbol_trades_today = len([t for t in self.daily_trades 
                                  if t['symbol'] == symbol and t['date'] == datetime.now().date()])
        if symbol_trades_today >= 10:  # Limit trades per symbol per day
            return False, "Max daily trades for symbol reached"
            
        return True, "OK"
    
    def update_pnl(self, pnl, symbol, volume, trade_type):
        """Update P&L and trade history"""
        self.current_balance += pnl
        self.daily_pnl += pnl
        
        trade_record = {
            'timestamp': datetime.now(),
            'date': datetime.now().date(),
            'symbol': symbol,
            'type': trade_type,
            'volume': volume,
            'pnl': pnl,
            'balance': self.current_balance
        }
        
        self.trade_history.append(trade_record)
        self.daily_trades.append(trade_record)
        
        # Reset daily tracking if new day
        if datetime.now().date() > self.start_of_day.date():
            self.daily_pnl = 0
            self.daily_trades = []
            self.start_of_day = datetime.now().replace(hour=0, minute=0, second=0)
    
    def get_risk_metrics(self):
        """Get current risk metrics"""
        metrics = {
            'current_balance': self.current_balance,
            'daily_pnl': self.daily_pnl,
            'daily_loss_limit': self.initial_balance * self.config['max_daily_loss'],
            'max_daily_loss_remaining': (self.initial_balance * self.config['max_daily_loss']) + self.daily_pnl,
            'total_trades': len(self.trade_history),
            'winning_trades': len([t for t in self.trade_history if t['pnl'] > 0]),
            'losing_trades': len([t for t in self.trade_history if t['pnl'] < 0]),
            'win_rate': 0
        }
        
        if metrics['total_trades'] > 0:
            metrics['win_rate'] = metrics['winning_trades'] / metrics['total_trades'] * 100
            
        return metrics
    
    def generate_risk_report(self):
        """Generate detailed risk report"""
        metrics = self.get_risk_metrics()
        
        report = f"""
        ⚠️ RISK MANAGEMENT REPORT
        ========================
        📊 Current Balance: ${metrics['current_balance']:.2f}
        📈 Daily P&L: ${metrics['daily_pnl']:.2f}
        🛡️ Daily Loss Limit: ${metrics['daily_loss_limit']:.2f}
        🔒 Remaining Loss Buffer: ${metrics['max_daily_loss_remaining']:.2f}
        
        📋 Trade Statistics:
          • Total Trades: {metrics['total_trades']}
          • Winning Trades: {metrics['winning_trades']}
          • Losing Trades: {metrics['losing_trades']}
          • Win Rate: {metrics['win_rate']:.1f}%
        
        ⚙️ Risk Settings:
          • Max Risk per Trade: {self.config['max_risk_per_trade']*100:.1f}%
          • Max Daily Loss: {self.config['max_daily_loss']*100:.1f}%
          • Max Concurrent Trades: {self.config['max_concurrent_trades']}
        """
        
        return report

# ==============================================================================
# 3. MARKET ANALYSIS & INDICATORS
# ==============================================================================

class MarketAnalyzer:
    def __init__(self):
        self.cache = {}
        
    def calculate_atr(self, df, period=14):
        """Calculate Average True Range"""
        high = df['high']
        low = df['low']
        close = df['close']
        
        tr1 = high - low
        tr2 = abs(high - close.shift())
        tr3 = abs(low - close.shift())
        
        tr = pd.concat([tr1, tr2, tr3], axis=1).max(axis=1)
        atr = tr.rolling(window=period).mean()
        
        return atr.iloc[-1] if not atr.empty else 0
    
    def calculate_rsi(self, df, period=14):
        """Calculate Relative Strength Index"""
        delta = df['close'].diff()
        gain = (delta.where(delta > 0, 0)).rolling(window=period).mean()
        loss = (-delta.where(delta < 0, 0)).rolling(window=period).mean()
        
        rs = gain / loss
        rsi = 100 - (100 / (1 + rs))
        
        return rsi.iloc[-1] if not rsi.empty else 50
    
    def calculate_macd(self, df, fast=12, slow=26, signal=9):
        """Calculate MACD"""
        exp1 = df['close'].ewm(span=fast, adjust=False).mean()
        exp2 = df['close'].ewm(span=slow, adjust=False).mean()
        macd = exp1 - exp2
        signal_line = macd.ewm(span=signal, adjust=False).mean()
        histogram = macd - signal_line
        
        return {
            'macd': macd.iloc[-1] if not macd.empty else 0,
            'signal': signal_line.iloc[-1] if not signal_line.empty else 0,
            'histogram': histogram.iloc[-1] if not histogram.empty else 0
        }
    
    def calculate_bollinger_bands(self, df, period=20, std_dev=2):
        """Calculate Bollinger Bands"""
        sma = df['close'].rolling(window=period).mean()
        std = df['close'].rolling(window=period).std()
        
        upper_band = sma + (std * std_dev)
        lower_band = sma - (std * std_dev)
        
        current_price = df['close'].iloc[-1]
        bb_position = (current_price - lower_band.iloc[-1]) / (upper_band.iloc[-1] - lower_band.iloc[-1])
        
        return {
            'upper': upper_band.iloc[-1] if not upper_band.empty else 0,
            'middle': sma.iloc[-1] if not sma.empty else 0,
            'lower': lower_band.iloc[-1] if not lower_band.empty else 0,
            'position': bb_position
        }
    
    def detect_candlestick_patterns(self, df):
        """Detect various candlestick patterns"""
        if len(df) < 3:
            return {}
            
        patterns = {}
        
        # Get last 3 candles
        c1 = df.iloc[-3] if len(df) >= 3 else None
        c2 = df.iloc[-2]
        c3 = df.iloc[-1]
        
        # Pin Bar detection (already implemented)
        patterns['pin_bar'] = detect_long_shadow_candle(df.tail(1))
        
        # Engulfing pattern
        if c1 is not None:
            # Bullish engulfing
            if (c2['close'] < c2['open'] and  # Previous candle is bearish
                c3['close'] > c3['open'] and  # Current candle is bullish
                c3['open'] < c2['close'] and   # Opens below previous close
                c3['close'] > c2['open']):     # Closes above previous open
                patterns['bullish_engulfing'] = True
                
            # Bearish engulfing
            elif (c2['close'] > c2['open'] and  # Previous candle is bullish
                  c3['close'] < c3['open'] and  # Current candle is bearish
                  c3['open'] > c2['close'] and   # Opens above previous close
                  c3['close'] < c2['open']):     # Closes below previous open
                patterns['bearish_engulfing'] = True
        
        # Doji detection
        body_size = abs(c3['close'] - c3['open'])
        total_range = c3['high'] - c3['low']
        
        if total_range > 0 and body_size / total_range < 0.1:
            upper_shadow = c3['high'] - max(c3['open'], c3['close'])
            lower_shadow = min(c3['open'], c3['close']) - c3['low']
            
            if upper_shadow > lower_shadow * 2:
                patterns['gravestone_doji'] = True
            elif lower_shadow > upper_shadow * 2:
                patterns['dragonfly_doji'] = True
            else:
                patterns['doji'] = True
        
        return patterns
    
    def analyze_market_condition(self, df, symbol_info):
        """Comprehensive market analysis"""
        if len(df) < 50:
            return {'trend': 'NEUTRAL', 'volatility': 'LOW', 'momentum': 'NEUTRAL'}
        
        # Trend analysis using moving averages
        ma_short = df['close'].rolling(window=10).mean().iloc[-1]
        ma_medium = df['close'].rolling(window=20).mean().iloc[-1]
        ma_long = df['close'].rolling(window=50).mean().iloc[-1]
        
        current_price = df['close'].iloc[-1]
        
        # Determine trend
        if current_price > ma_short > ma_medium > ma_long:
            trend = 'STRONG_BULLISH'
        elif current_price < ma_short < ma_medium < ma_long:
            trend = 'STRONG_BEARISH'
        elif current_price > ma_medium:
            trend = 'BULLISH'
        elif current_price < ma_medium:
            trend = 'BEARISH'
        else:
            trend = 'NEUTRAL'
        
        # Volatility analysis
        atr = self.calculate_atr(df)
        atr_percent = (atr / current_price * 100) if current_price > 0 else 0
        
        if atr_percent > 1.5:
            volatility = 'HIGH'
        elif atr_percent > 0.5:
            volatility = 'MEDIUM'
        else:
            volatility = 'LOW'
        
        # Momentum analysis
        rsi = self.calculate_rsi(df)
        macd_data = self.calculate_macd(df)
        
        if rsi > 70:
            momentum = 'OVERBOUGHT'
        elif rsi < 30:
            momentum = 'OVERSOLD'
        elif macd_data['histogram'] > 0:
            momentum = 'BULLISH'
        elif macd_data['histogram'] < 0:
            momentum = 'BEARISH'
        else:
            momentum = 'NEUTRAL'
        
        return {
            'trend': trend,
            'volatility': volatility,
            'momentum': momentum,
            'rsi': rsi,
            'atr': atr,
            'atr_percent': atr_percent,
            'macd_histogram': macd_data['histogram']
        }

# ==============================================================================
# 4. TRADE ANALYZER & PERFORMANCE TRACKING
# ==============================================================================

class TradeAnalyzer:
    def __init__(self):
        self.trades = []
        self.daily_stats = {}
        
    def add_trade(self, trade_data):
        """Add a trade to analyzer"""
        self.trades.append(trade_data)
        
        # Update daily stats
        trade_date = trade_data.get('date', datetime.now().date())
        if isinstance(trade_date, str):
            trade_date = datetime.fromisoformat(trade_date).date()
            
        if trade_date not in self.daily_stats:
            self.daily_stats[trade_date] = {
                'trades': 0,
                'winning_trades': 0,
                'losing_trades': 0,
                'total_pnl': 0,
                'max_win': 0,
                'max_loss': 0
            }
        
        self.daily_stats[trade_date]['trades'] += 1
        self.daily_stats[trade_date]['total_pnl'] += trade_data.get('pnl', 0)
        
        if trade_data.get('pnl', 0) > 0:
            self.daily_stats[trade_date]['winning_trades'] += 1
            self.daily_stats[trade_date]['max_win'] = max(
                self.daily_stats[trade_date]['max_win'], 
                trade_data.get('pnl', 0)
            )
        else:
            self.daily_stats[trade_date]['losing_trades'] += 1
            self.daily_stats[trade_date]['max_loss'] = min(
                self.daily_stats[trade_date]['max_loss'], 
                trade_data.get('pnl', 0)
            )
    
    def analyze_trade_patterns(self):
        """Analyze trading patterns"""
        if not self.trades:
            return {}
        
        df = pd.DataFrame(self.trades)
        
        analysis = {
            'total_trades': len(df),
            'winning_trades': len(df[df['pnl'] > 0]),
            'losing_trades': len(df[df['pnl'] < 0]),
            'break_even_trades': len(df[df['pnl'] == 0]),
            'total_pnl': df['pnl'].sum(),
            'avg_win': df[df['pnl'] > 0]['pnl'].mean() if len(df[df['pnl'] > 0]) > 0 else 0,
            'avg_loss': df[df['pnl'] < 0]['pnl'].mean() if len(df[df['pnl'] < 0]) > 0 else 0,
            'largest_win': df['pnl'].max(),
            'largest_loss': df['pnl'].min(),
            'win_rate': (len(df[df['pnl'] > 0]) / len(df) * 100) if len(df) > 0 else 0,
            'profit_factor': abs(df[df['pnl'] > 0]['pnl'].sum() / df[df['pnl'] < 0]['pnl'].sum()) 
                           if df[df['pnl'] < 0]['pnl'].sum() != 0 else float('inf')
        }
        
        # Symbol analysis
        if 'symbol' in df.columns:
            symbol_stats = {}
            for symbol in df['symbol'].unique():
                symbol_df = df[df['symbol'] == symbol]
                symbol_win_rate = (len(symbol_df[symbol_df['pnl'] > 0]) / len(symbol_df) * 100) if len(symbol_df) > 0 else 0
                
                symbol_stats[symbol] = {
                    'trades': len(symbol_df),
                    'total_pnl': symbol_df['pnl'].sum(),
                    'win_rate': symbol_win_rate,
                    'avg_pnl': symbol_df['pnl'].mean()
                }
            
            analysis['symbol_stats'] = symbol_stats
        
        # Time-based analysis
        if 'timestamp' in df.columns:
            df['hour'] = pd.to_datetime(df['timestamp']).dt.hour
            hourly_stats = df.groupby('hour').agg({
                'pnl': ['count', 'sum', 'mean']
            }).round(2)
            analysis['hourly_stats'] = hourly_stats.to_dict()
        
        return analysis
    
    def generate_report(self, detailed=False):
        """Generate trading report"""
        analysis = self.analyze_trade_patterns()
        
        if not analysis:
            return "No trades to analyze"
        
        report = f"""
        📊 TRADING PERFORMANCE REPORT
        =============================
        📈 Overall Performance:
          • Total Trades: {analysis['total_trades']}
          • Winning Trades: {analysis['winning_trades']}
          • Losing Trades: {analysis['losing_trades']}
          • Win Rate: {analysis['win_rate']:.1f}%
          • Total P&L: ${analysis['total_pnl']:.2f}
          • Profit Factor: {analysis['profit_factor']:.2f}
        
        📊 Trade Statistics:
          • Average Win: ${analysis['avg_win']:.2f}
          • Average Loss: ${analysis['avg_loss']:.2f}
          • Largest Win: ${analysis['largest_win']:.2f}
          • Largest Loss: ${analysis['largest_loss']:.2f}
          • Risk/Reward Ratio: {abs(analysis['avg_win']/analysis['avg_loss']):.2f} 
            if analysis['avg_loss'] != 0 else "N/A"
        """
        
        if detailed and 'symbol_stats' in analysis:
            report += "\n        📊 Performance by Symbol:\n"
            for symbol, stats in analysis['symbol_stats'].items():
                report += f"          • {symbol}: {stats['trades']} trades, " \
                         f"P&L: ${stats['total_pnl']:.2f}, " \
                         f"Win Rate: {stats['win_rate']:.1f}%\n"
        
        # Daily stats
        if self.daily_stats:
            report += "\n        📅 Daily Performance:\n"
            for date, stats in sorted(self.daily_stats.items())[-5:]:  # Last 5 days
                daily_win_rate = (stats['winning_trades'] / stats['trades'] * 100) if stats['trades'] > 0 else 0
                report += f"          • {date}: {stats['trades']} trades, " \
                         f"P&L: ${stats['total_pnl']:.2f}, " \
                         f"Win Rate: {daily_win_rate:.1f}%\n"
        
        return report
    
    def save_report(self, filename=None):
        """Save report to file"""
        if filename is None:
            filename = f"reports/trading_report_{datetime.now().strftime('%Y%m%d_%H%M%S')}.txt"
        
        os.makedirs("reports", exist_ok=True)
        report = self.generate_report(detailed=True)
        
        with open(filename, 'w', encoding='utf-8') as f:
            f.write(report)
        
        print(f"✅ Report saved to: {filename}")
        return filename

# ==============================================================================
# 5. AI MODEL MANAGEMENT
# ==============================================================================

try:
    from tensorflow.keras.models import load_model, Sequential
    from tensorflow.keras.layers import Conv1D, LSTM, Dense, Dropout, BatchNormalization
    from tensorflow.keras.optimizers import Adam
    from tensorflow.keras.callbacks import EarlyStopping, ReduceLROnPlateau
    TENSORFLOW_AVAILABLE = True
except ImportError:
    TENSORFLOW_AVAILABLE = False
    print("⚠️ TensorFlow không khả dụng, sử dụng Mock Model")
    
    class MockModel:
        def predict(self, x, verbose=0): 
            return np.random.random((len(x), 1))
        def fit(self, *args, **kwargs): 
            return type('History', (), {'history': {'accuracy': [0.6], 'loss': [0.5]}})()
        def compile(self, *args, **kwargs): pass
        def save(self, path): pass
        def summary(self): pass
    
    def load_model(path): 
        return MockModel()
    
    class Sequential:
        def __init__(self, layers=None): pass
        def compile(self, *args, **kwargs): pass
        def fit(self, *args, **kwargs): 
            return type('History', (), {'history': {'accuracy': [0.6], 'loss': [0.5]}})()
        def save(self, path): pass
        def summary(self): pass
    
    class Conv1D: pass
    class LSTM: pass
    class Dense: pass
    class Dropout: pass
    class BatchNormalization: pass
    class Adam: pass

class AIModelManager:
    def __init__(self):
        self.models = {}
        self.scalers = {}
        self.model_cache = {}
        
    def create_model(self, input_shape):
        """Create enhanced neural network model"""
        if not TENSORFLOW_AVAILABLE:
            return MockModel()
            
        model = Sequential([
            Conv1D(32, 3, activation='relu', input_shape=input_shape),
            BatchNormalization(),
            Dropout(0.2),
            
            Conv1D(64, 3, activation='relu'),
            BatchNormalization(),
            Dropout(0.2),
            
            LSTM(32, return_sequences=True),
            Dropout(0.2),
            
            LSTM(16, return_sequences=False),
            Dropout(0.2),
            
            Dense(16, activation='relu'),
            Dense(8, activation='relu'),
            Dense(1, activation='sigmoid')
        ])
        
        model.compile(
            optimizer=Adam(learning_rate=0.001),
            loss='binary_crossentropy',
            metrics=['accuracy', 'AUC']
        )
        
        return model
    
    def prepare_features(self, df, symbol):
        """Prepare features for AI model"""
        # Basic OHLCV features
        features = df[['open', 'high', 'low', 'close', 'tick_volume']].copy()
        
        # Technical indicators
        features['returns'] = df['close'].pct_change()
        features['volatility'] = df['close'].rolling(5).std()
        features['volume_ma'] = df['tick_volume'].rolling(5).mean()
        
        # Price position
        features['high_low_range'] = (df['high'] - df['low']) / df['close']
        
        # Fill NaN values
        features = features.fillna(method='bfill').fillna(method='ffill')
        
        return features
    
    def train_model(self, symbol, df, sequence_length=20):
        """Train model for specific symbol"""
        try:
            # Prepare features
            features = self.prepare_features(df, symbol)
            
            if len(features) < sequence_length + 10:
                print(f"❌ Không đủ dữ liệu để train {symbol}")
                return None
            
            # Scale features
            scaler = MinMaxScaler()
            scaled_features = scaler.fit_transform(features)
            
            # Create labels (1 if next close > current close)
            labels = (df['close'].shift(-1) > df['close']).astype(int).values
            
            # Create sequences
            sequences, labels_seq = [], []
            for i in range(sequence_length, len(scaled_features) - 1):
                sequences.append(scaled_features[i - sequence_length:i])
                labels_seq.append(labels[i])
            
            X, y = np.array(sequences), np.array(labels_seq)
            
            if len(X) < 50:
                print(f"❌ Không đủ samples cho {symbol}: {len(X)}")
                return None
            
            # Split data
            split_idx = int(len(X) * 0.8)
            X_train, X_val = X[:split_idx], X[split_idx:]
            y_train, y_val = y[:split_idx], y[split_idx:]
            
            # Create and train model
            model = self.create_model((sequence_length, X_train.shape[2]))
            
            callbacks = [
                EarlyStopping(patience=5, restore_best_weights=True),
                ReduceLROnPlateau(factor=0.5, patience=3)
            ]
            
            history = model.fit(
                X_train, y_train,
                validation_data=(X_val, y_val),
                epochs=20,
                batch_size=32,
                callbacks=callbacks,
                verbose=0
            )
            
            # Save model and scaler
            os.makedirs(f"models/{symbol}", exist_ok=True)
            model.save(f"models/{symbol}/model.h5")
            np.save(f"models/{symbol}/scaler.npy", scaler.scale_)
            np.save(f"models/{symbol}/min.npy", scaler.min_)
            
            # Cache model
            self.models[symbol] = model
            self.scalers[symbol] = scaler
            
            val_acc = history.history['val_accuracy'][-1]
            print(f"✅ Model {symbol} trained - Val Accuracy: {val_acc:.3f}")
            
            return model
            
        except Exception as e:
            print(f"❌ Lỗi training model {symbol}: {str(e)}")
            traceback.print_exc()
            return None
    
    def load_model(self, symbol):
        """Load pre-trained model"""
        if symbol in self.models:
            return self.models[symbol]
        
        model_path = f"models/{symbol}/model.h5"
        if os.path.exists(model_path) and TENSORFLOW_AVAILABLE:
            try:
                model = load_model(model_path)
                self.models[symbol] = model
                
                # Load scaler
                scale_path = f"models/{symbol}/scaler.npy"
                min_path = f"models/{symbol}/min.npy"
                
                if os.path.exists(scale_path) and os.path.exists(min_path):
                    scaler = MinMaxScaler()
                    scaler.scale_ = np.load(scale_path)
                    scaler.min_ = np.load(min_path)
                    self.scalers[symbol] = scaler
                
                print(f"✅ Loaded pre-trained model for {symbol}")
                return model
                
            except Exception as e:
                print(f"❌ Lỗi loading model {symbol}: {e}")
        
        # Return mock model if no trained model
        return MockModel()
    
    def predict(self, symbol, data_df, sequence_length=20):
        """Make prediction for symbol"""
        if symbol not in self.models:
            self.load_model(symbol)
        
        if symbol not in self.scalers:
            return 0.5  # Neutral prediction
        
        # Prepare features
        features = self.prepare_features(data_df, symbol)
        
        if len(features) < sequence_length:
            return 0.5
        
        # Scale features
        scaled = self.scalers[symbol].transform(features.tail(sequence_length))
        
        # Reshape for prediction
        X = scaled.reshape(1, sequence_length, -1)
        
        # Make prediction
        try:
            prediction = self.models[symbol].predict(X, verbose=0)[0][0]
            return float(prediction)
        except:
            return 0.5

# ==============================================================================
# 6. TRADING STRATEGY & EXECUTION
# ==============================================================================

def get_trading_settings():
    """Get trading settings with validation"""
    print("\n" + "="*60)
    print("🤖 AI MULTI-SYMBOL HEDGE TRADING SYSTEM - SETUP")
    print("="*60)
    
    try:
        # General settings
        max_hedge_duration = int(input("Thời gian tối đa cho 1 vòng hedge (phút) [30]: ") or "30")
        take_profit_pips = float(input("Mức chốt lời mong muốn (pips) [20]: ") or "20")
        stop_loss_pips = float(input("Mức cắt lỗ (pips) [30]: ") or "30")
        pin_bar_ratio = float(input("Tỷ lệ rút râu (Shadow/Body Ratio) [2.0]: ") or "2.0")
        
        # AI Settings
        ai_confidence_threshold = float(input("Ngưỡng tin cậy AI (0.1-0.9) [0.7]: ") or "0.7")
        use_ai_for_entry = input("Sử dụng AI cho điểm vào lệnh? (y/n) [y]: ") or "y"
        use_ai_for_exit = input("Sử dụng AI cho điểm ra lệnh? (y/n) [y]: ") or "y"
        
        # Symbols configuration
        default_symbols = ['XAUUSD', 'BTCUSD', 'EURUSD', 'GBPUSD']
        symbols_config = {}
        
        print("\n" + "-"*60)
        print("CÀI ĐẶT SYMBOLS:")
        print("-"*60)
        
        for symbol in default_symbols:
            print(f"\n🔹 Cài đặt cho {symbol}")
            enabled = input(f"  Giao dịch {symbol}? (y/n) [y]: ") or "y"
            
            if enabled.lower() != 'y':
                continue
                
            # Default lot sizes
            if symbol == 'XAUUSD':
                default_lot = "0.01"
                max_spread = "10"
            elif symbol == 'BTCUSD':
                default_lot = "0.001"
                max_spread = "50"
            else:
                default_lot = "0.1"
                max_spread = "5"
            
            lot_size = float(input(f"  Khối lượng (lot) [{default_lot}]: ") or default_lot)
            max_spread_input = float(input(f"  Spread tối đa (pips) [{max_spread}]: ") or max_spread)
            max_trades_per_day = int(input(f"  Số lệnh tối đa/ngày [10]: ") or "10")
            
            symbols_config[symbol] = {
                'lot_size': lot_size,
                'enabled': True,
                'max_spread': max_spread_input,
                'max_trades_per_day': max_trades_per_day,
                'use_ai': True
            }
        
        return {
            'symbols_config': symbols_config,
            'take_profit_pips': take_profit_pips,
            'stop_loss_pips': stop_loss_pips,
            'max_hedge_duration': max_hedge_duration * 60,
            'pin_bar_ratio': pin_bar_ratio,
            'ai_settings': {
                'confidence_threshold': ai_confidence_threshold,
                'use_for_entry': use_ai_for_entry.lower() == 'y',
                'use_for_exit': use_ai_for_exit.lower() == 'y'
            }
        }
        
    except Exception as e:
        print(f"❌ Lỗi cài đặt: {e}")
        # Default settings
        return {
            'symbols_config': {
                'XAUUSD': {'lot_size': 0.01, 'enabled': True, 'max_spread': 10, 'max_trades_per_day': 10, 'use_ai': True},
                'BTCUSD': {'lot_size': 0.001, 'enabled': True, 'max_spread': 50, 'max_trades_per_day': 10, 'use_ai': True}
            },
            'take_profit_pips': 20,
            'stop_loss_pips': 30,
            'max_hedge_duration': 1800,
            'pin_bar_ratio': 2.0,
            'ai_settings': {
                'confidence_threshold': 0.7,
                'use_for_entry': True,
                'use_for_exit': True
            }
        }

def calculate_profit_loss(entry_price, current_price, order_type, volume, point, tick_value):
    """Calculate profit/loss accurately"""
    if order_type == "BUY":
        pips = (current_price - entry_price) / point
    else:
        pips = (entry_price - current_price) / point
    
    return pips * tick_value * volume

def detect_long_shadow_candle(data_df, min_shadow_ratio=2.0):
    """Detect pin bar candles"""
    if len(data_df) < 1:
        return None
        
    current = data_df.iloc[-1]
    
    body = abs(current['open'] - current['close'])
    upper_shadow = current['high'] - max(current['open'], current['close'])
    lower_shadow = min(current['open'], current['close']) - current['low']
    candle_range = current['high'] - current['low']
    
    # Ignore doji or small range candles
    if body < candle_range * 0.1 or candle_range < 0.00001:
        return None

    # BULLISH PIN BAR
    if lower_shadow > min_shadow_ratio * body and lower_shadow > upper_shadow:
        return "BULLISH_PIN"
        
    # BEARISH PIN BAR
    elif upper_shadow > min_shadow_ratio * body and upper_shadow > lower_shadow:
        return "BEARISH_PIN"
            
    return None

class HedgeTradingSystem:
    def __init__(self, mt5_connector, models, trade_settings, risk_manager, logger, market_analyzer):
        self.mt5 = mt5_connector
        self.models = models
        self.settings = trade_settings
        self.risk_manager = risk_manager
        self.logger = logger
        self.analyzer = market_analyzer
        
        self.trading_symbols = [sym for sym, cfg in trade_settings['symbols_config'].items() if cfg['enabled']]
        self.hedge_status = {symbol: {'start_time': None, 'cycle': 0, 'state': 'IDLE'} 
                            for symbol in self.trading_symbols}
        
        self.trade_analyzer = TradeAnalyzer()
        
    def check_market_conditions(self, symbol):
        """Check if market conditions are suitable for trading"""
        symbol_info = self.mt5.get_symbol_info(symbol)
        
        # Check spread
        current_spread = symbol_info['spread'] / symbol_info['point']
        max_spread = self.settings['symbols_config'][symbol]['max_spread']
        
        if current_spread > max_spread:
            self.logger.info(f"⚠️ {symbol}: Spread quá cao ({current_spread:.1f} > {max_spread})")
            return False
            
        # Check if market is open (in real MT5)
        # For mock, we'll assume it's always open
        
        return True
    
    def setup_initial_sl_tp(self, symbol):
        """Set initial SL/TP for hedge positions"""
        symbol_info = self.mt5.get_symbol_info(symbol)
        stop_loss_pips = self.settings['stop_loss_pips']
        take_profit_pips = self.settings['take_profit_pips']
        
        open_positions = self.mt5.get_open_positions(symbol)
        
        for position in open_positions:
            entry_price = position['entry_price']
            order_type = position['order_type']
            
            # Calculate SL/TP prices
            point = symbol_info['point']
            
            if order_type == "BUY":
                sl_price = entry_price - (stop_loss_pips * point)
                tp_price = entry_price + (take_profit_pips * point)
            else:
                sl_price = entry_price + (stop_loss_pips * point)
                tp_price = entry_price - (take_profit_pips * point)
            
            # Round prices
            precision = 2 if 'XAU' in symbol else (0 if 'BTC' in symbol else 5)
            sl_price = round(sl_price, precision)
            tp_price = round(tp_price, precision)
            
            # Set SL/TP
            if self.mt5.modify_order(position['ticket'], sl=sl_price, tp=tp_price):
                self.logger.info(f"⚙️ {symbol}: Đặt SL/TP #{position['ticket']} "
                               f"SL={sl_price:.5f}, TP={tp_price:.5f}")
    
    def initiate_hedge(self, symbol):
        """Initiate hedge position for symbol"""
        if not self.check_market_conditions(symbol):
            return False
        
        symbol_config = self.settings['symbols_config'][symbol]
        lot_size = symbol_config['lot_size']
        
        # Check risk limits
        current_positions = self.mt5.get_open_positions()
        can_trade, reason = self.risk_manager.can_open_trade(symbol, current_positions)
        
        if not can_trade:
            self.logger.info(f"⛔ {symbol}: Không thể vào lệnh - {reason}")
            return False
        
        self.logger.info(f"🔄 {symbol}: Khởi tạo HEDGE - BUY/SELL {lot_size} lot")
        
        # Open BUY position
        result_buy = self.mt5.place_order(
            symbol, 
            self.mt5.ORDER_TYPE_BUY, 
            lot_size,
            comment=f"HEDGE_BUY_CYCLE{self.hedge_status[symbol]['cycle']+1}"
        )
        
        # Open SELL position
        result_sell = self.mt5.place_order(
            symbol,
            self.mt5.ORDER_TYPE_SELL,
            lot_size,
            comment=f"HEDGE_SELL_CYCLE{self.hedge_status[symbol]['cycle']+1}"
        )
        
        if result_buy.get('retcode') == 10009 and result_sell.get('retcode') == 10009:
            self.hedge_status[symbol]['start_time'] = time.time()
            self.hedge_status[symbol]['cycle'] += 1
            self.hedge_status[symbol]['state'] = 'HEDGE_ACTIVE'
            
            # Set initial SL/TP
            self.setup_initial_sl_tp(symbol)
            
            self.logger.info(f"✅ {symbol}: Hedge cycle #{self.hedge_status[symbol]['cycle']} started")
            return True
        
        return False
    
    def manage_hedge_positions(self, symbol, data_df):
        """Manage active hedge positions"""
        open_positions = self.mt5.get_open_positions(symbol)
        
        if len(open_positions) == 2:
            # Both positions active - use AI to decide which to close
            self.manage_active_hedge(symbol, data_df, open_positions)
            
        elif len(open_positions) == 1:
            # One position closed - manage remaining position
            self.manage_recovery_position(symbol, data_df, open_positions[0])
            
        elif len(open_positions) == 0:
            # No positions - reset state
            self.hedge_status[symbol]['state'] = 'IDLE'
    
    def manage_active_hedge(self, symbol, data_df, positions):
        """Manage when both hedge positions are active"""
        # Get AI prediction
        ai_prediction = self.models.predict(symbol, data_df) if symbol in self.models else 0.5
        
        # Analyze market
        market_analysis = self.analyzer.analyze_market_condition(data_df, 
                                                                self.mt5.get_symbol_info(symbol))
        
        buy_position = next((p for p in positions if p['order_type'] == 'BUY'), None)
        sell_position = next((p for p in positions if p['order_type'] == 'SELL'), None)
        
        # AI strongly bullish (> threshold) - close SELL, keep BUY
        if (self.settings['ai_settings']['use_for_exit'] and 
            ai_prediction > self.settings['ai_settings']['confidence_threshold'] and 
            sell_position):
            
            self.close_position_with_ai(sell_position, "AI_BULLISH_SIGNAL", ai_prediction)
            
        # AI strongly bearish (< 1-threshold) - close BUY, keep SELL
        elif (self.settings['ai_settings']['use_for_exit'] and 
              ai_prediction < (1 - self.settings['ai_settings']['confidence_threshold']) and 
              buy_position):
            
            self.close_position_with_ai(buy_position, "AI_BEARISH_SIGNAL", ai_prediction)
        
        # Check for pin bar signals
        pin_signal = detect_long_shadow_candle(data_df, self.settings['pin_bar_ratio'])
        
        if pin_signal == "BEARISH_PIN" and buy_position:
            self.close_position_with_pin(buy_position, "BEARISH_PIN")
        elif pin_signal == "BULLISH_PIN" and sell_position:
            self.close_position_with_pin(sell_position, "BULLISH_PIN")
    
    def manage_recovery_position(self, symbol, data_df, position):
        """Manage single remaining position after one hedge leg closed"""
        # Move SL to break-even
        self.move_sl_to_breakeven(position)
        
        # Check for exit signals
        should_exit = False
        exit_reason = ""
        
        # Check time limit
        if (self.hedge_status[symbol]['start_time'] and 
            (time.time() - self.hedge_status[symbol]['start_time']) > self.settings['max_hedge_duration']):
            
            should_exit = True
            exit_reason = "TIME_LIMIT_REACHED"
        
        # Check pin bar signal
        pin_signal = detect_long_shadow_candle(data_df, self.settings['pin_bar_ratio'])
        
        if position['order_type'] == 'BUY' and pin_signal == "BEARISH_PIN":
            should_exit = True
            exit_reason = "BEARISH_PIN_EXIT"
        elif position['order_type'] == 'SELL' and pin_signal == "BULLISH_PIN":
            should_exit = True
            exit_reason = "BULLISH_PIN_EXIT"
        
        # Check AI signal
        if self.settings['ai_settings']['use_for_exit']:
            ai_prediction = self.models.predict(symbol, data_df) if symbol in self.models else 0.5
            
            if position['order_type'] == 'BUY' and ai_prediction < 0.3:
                should_exit = True
                exit_reason = f"AI_BEARISH_{ai_prediction:.3f}"
            elif position['order_type'] == 'SELL' and ai_prediction > 0.7:
                should_exit = True
                exit_reason = f"AI_BULLISH_{ai_prediction:.3f}"
        
        if should_exit:
            self.close_position_manually(position, exit_reason)
            self.hedge_status[symbol]['state'] = 'IDLE'
    
    def move_sl_to_breakeven(self, position):
        """Move stop loss to break-even"""
        if position.get('sl_moved_to_be', False):
            return
            
        symbol_info = self.mt5.get_symbol_info(position['symbol'])
        entry_price = position['entry_price']
        
        # Round to appropriate precision
        precision = 2 if 'XAU' in position['symbol'] else (0 if 'BTC' in position['symbol'] else 5)
        be_price = round(entry_price, precision)
        
        # Move SL to break-even and remove TP
        if self.mt5.modify_order(position['ticket'], sl=be_price, tp=0.0):
            position['sl'] = be_price
            position['tp'] = 0.0
            position['sl_moved_to_be'] = True
            
            self.logger.info(f"🛡️ {position['symbol']}: Đã dời SL về breakeven "
                           f"#{position['ticket']} tại {be_price:.5f}")
    
    def close_position_with_ai(self, position, reason, ai_confidence):
        """Close position based on AI signal"""
        symbol_info = self.mt5.get_symbol_info(position['symbol'])
        current_price = symbol_info['bid'] if position['order_type'] == "BUY" else symbol_info['ask']
        
        profit = calculate_profit_loss(
            position['entry_price'], current_price,
            position['order_type'], position['volume'],
            symbol_info['point'], symbol_info['tick_value']
        )
        
        if self.mt5.close_position(position['ticket'], profit):
            # Update risk manager
            self.risk_manager.update_pnl(profit, position['symbol'], position['volume'], 'CLOSE')
            
            # Log trade
            self.trade_analyzer.add_trade({
                'symbol': position['symbol'],
                'type': position['order_type'],
                'volume': position['volume'],
                'entry_price': position['entry_price'],
                'exit_price': current_price,
                'pnl': profit,
                'reason': reason,
                'ai_confidence': ai_confidence,
                'timestamp': datetime.now().isoformat()
            })
            
            self.logger.info(f"🤖 {position['symbol']}: AI đóng lệnh #{position['ticket']} "
                           f"{position['order_type']} | P&L: ${profit:.2f} | "
                           f"Lý do: {reason} (Confidence: {ai_confidence:.3f})")
    
    def close_position_with_pin(self, position, reason):
        """Close position based on pin bar signal"""
        symbol_info = self.mt5.get_symbol_info(position['symbol'])
        current_price = symbol_info['bid'] if position['order_type'] == "BUY" else symbol_info['ask']
        
        profit = calculate_profit_loss(
            position['entry_price'], current_price,
            position['order_type'], position['volume'],
            symbol_info['point'], symbol_info['tick_value']
        )
        
        if self.mt5.close_position(position['ticket'], profit):
            self.risk_manager.update_pnl(profit, position['symbol'], position['volume'], 'CLOSE')
            
            self.trade_analyzer.add_trade({
                'symbol': position['symbol'],
                'type': position['order_type'],
                'volume': position['volume'],
                'entry_price': position['entry_price'],
                'exit_price': current_price,
                'pnl': profit,
                'reason': reason,
                'timestamp': datetime.now().isoformat()
            })
            
            self.logger.info(f"📊 {position['symbol']}: Rút râu đóng lệnh #{position['ticket']} "
                           f"{position['order_type']} | P&L: ${profit:.2f} | Lý do: {reason}")
    
    def close_position_manually(self, position, reason):
        """Manually close position"""
        symbol_info = self.mt5.get_symbol_info(position['symbol'])
        current_price = symbol_info['bid'] if position['order_type'] == "BUY" else symbol_info['ask']
        
        profit = calculate_profit_loss(
            position['entry_price'], current_price,
            position['order_type'], position['volume'],
            symbol_info['point'], symbol_info['tick_value']
        )
        
        if self.mt5.close_position(position['ticket'], profit):
            self.risk_manager.update_pnl(profit, position['symbol'], position['volume'], 'CLOSE')
            
            self.trade_analyzer.add_trade({
                'symbol': position['symbol'],
                'type': position['order_type'],
                'volume': position['volume'],
                'entry_price': position['entry_price'],
                'exit_price': current_price,
                'pnl': profit,
                'reason': reason,
                'timestamp': datetime.now().isoformat()
            })
            
            self.logger.info(f"⏰ {position['symbol']}: Đóng lệnh #{position['ticket']} "
                           f"{position['order_type']} | P&L: ${profit:.2f} | Lý do: {reason}")
    
    def run_trading_cycle(self):
        """Run one trading cycle for all symbols"""
        try:
            # Get data for all symbols
            symbol_data = {}
            for symbol in self.trading_symbols:
                data_df = self.mt5.get_rates(symbol, count=100)
                if data_df is not None and len(data_df) > 20:
                    symbol_data[symbol] = data_df
            
            # Process each symbol
            for symbol in self.trading_symbols:
                if symbol not in symbol_data:
                    continue
                    
                data_df = symbol_data[symbol]
                current_state = self.hedge_status[symbol]['state']
                
                # Check if we should initiate new hedge
                if current_state == 'IDLE':
                    # Add some delay between hedge initiations
                    last_start = self.hedge_status[symbol]['start_time']
                    if last_start and (time.time() - last_start) < 60:  # Wait 60 seconds
                        continue
                    
                    # Optional: Use AI for entry decision
                    if self.settings['ai_settings']['use_for_entry']:
                        ai_prediction = self.models.predict(symbol, data_df) if symbol in self.models else 0.5
                        
                        # Only enter if AI is not strongly biased (for hedge strategy)
                        if 0.3 < ai_prediction < 0.7:
                            self.initiate_hedge(symbol)
                    else:
                        self.initiate_hedge(symbol)
                
                # Manage active positions
                elif current_state == 'HEDGE_ACTIVE':
                    self.manage_hedge_positions(symbol, data_df)
            
            # Display dashboard
            self.display_dashboard(symbol_data)
            
            return True
            
        except Exception as e:
            self.logger.error(f"❌ Lỗi trong trading cycle: {e}\n{traceback.format_exc()}")
            return False
    
    def display_dashboard(self, symbol_data):
        """Display trading dashboard"""
        account_info = self.mt5.get_account_info()
        risk_metrics = self.risk_manager.get_risk_metrics()
        
        print(f"\n{'='*80}")
        print(f"📊 AI HEDGE TRADING DASHBOARD - {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}")
        print(f"{'='*80}")
        print(f"💰 TÀI KHOẢN: Số dư: ${account_info['balance']:.2f} | "
              f"Equity: ${account_info['equity']:.2f} | "
              f"Margin Level: {account_info['margin_level']:.1f}%")
        
        print(f"📈 PERFORMANCE: Daily P&L: ${risk_metrics['daily_pnl']:.2f} | "
              f"Win Rate: {risk_metrics['win_rate']:.1f}% | "
              f"Trades: {risk_metrics['total_trades']}")
        
        print(f"\n{'─'*80}")
        print("🔀 VỊ TRÍ HIỆN TẠI:")
        
        all_positions = self.mt5.get_open_positions()
        if not all_positions:
            print("    Không có vị trí nào đang mở")
        else:
            for symbol in self.trading_symbols:
                symbol_positions = [p for p in all_positions if p['symbol'] == symbol]
                if symbol_positions:
                    total_profit = sum(p.get('current_profit', 0) for p in symbol_positions)
                    status = self.hedge_status[symbol]['state']
                    
                    print(f"    {symbol} [{status}]: {len(symbol_positions)} lệnh | "
                          f"P&L: ${total_profit:.2f}")
                    
                    for pos in symbol_positions:
                        profit_color = "🟢" if pos.get('current_profit', 0) >= 0 else "🔴"
                        print(f"      ↳ #{pos['ticket']} {pos['order_type']} {pos['volume']}lot "
                              f"{profit_color} ${pos.get('current_profit', 0):.2f} | "
                              f"SL: {pos.get('sl', 0):.5f} | TP: {pos.get('tp', 0):.5f}")
        
        print(f"\n{'─'*80}")
        print("📊 THỐNG KÊ THEO SYMBOL:")
        
        for symbol in self.trading_symbols:
            if symbol in symbol_data:
                # Basic market analysis
                data_df = symbol_data[symbol]
                if len(data_df) > 20:
                    market_cond = self.analyzer.analyze_market_condition(
                        data_df, self.mt5.get_symbol_info(symbol)
                    )
                    
                    # AI prediction
                    ai_pred = self.models.predict(symbol, data_df) if symbol in self.models else 0.5
                    
                    print(f"    {symbol}: Giá: {data_df['close'].iloc[-1]:.5f} | "
                          f"Xu hướng: {market_cond['trend']} | "
                          f"RSI: {market_cond['rsi']:.1f} | "
                          f"AI: {ai_pred:.3f}")
        
        print(f"{'='*80}\n")

# ==============================================================================
# 7. MAIN PROGRAM
# ==============================================================================

def main():
    """Main program entry point"""
    
    # Initialize enhanced logging
    logger = EnhancedLogger().get_logger("AI_Hedge_Pro")
    
    print("\n" + "="*80)
    print("🤖 AI MULTI-SYMBOL HEDGE TRADING SYSTEM v2.0")
    print("="*80)
    
    try:
        # Load configuration
        try:
            with open("config.json") as f:
                config = json.load(f)
        except FileNotFoundError:
            config = {
                "model_settings": {
                    "sequence_length": 20,
                    "retrain_interval_hours": 24
                },
                "trading_hours": {
                    "start": "00:00",
                    "end": "23:59"
                },
                "backtest_mode": False
            }
            os.makedirs("models", exist_ok=True)
            with open("config.json", "w") as f:
                json.dump(config, f, indent=2)
        
        # Get trading settings from user
        trade_settings = get_trading_settings()
        
        # Initialize MT5 connector
        mt5 = EnhancedMockMT5Connector()
        
        if mt5.connect():
            logger.info("✅ Kết nối MT5 Enhanced thành công!")
        else:
            logger.info("🔶 Chạy ở chế độ DEMO Enhanced")
            mt5.connect()
        
        # Initialize systems
        risk_manager = RiskManager(
            initial_balance=mt5.get_account_info()['balance'],
            config={
                'max_risk_per_trade': 0.02,
                'max_daily_loss': 0.05,
                'max_concurrent_trades': 10,
                'max_lot_per_symbol': 5.0,
                'min_balance_for_trading': 1000.0
            }
        )
        
        market_analyzer = MarketAnalyzer()
        ai_model_manager = AIModelManager()
        
        # Train or load models for each symbol
        trading_symbols = [sym for sym, cfg in trade_settings['symbols_config'].items() if cfg['enabled']]
        models = {}
        
        print("\n" + "-"*80)
        print("🔄 TRAINING/LOADING AI MODELS")
        print("-"*80)
        
        for symbol in trading_symbols:
            try:
                logger.info(f"Đang xử lý model cho {symbol}...")
                
                # Get training data
                data_df = mt5.get_rates(symbol, count=500)
                
                if len(data_df) > 100:
                    # Train new model
                    model = ai_model_manager.train_model(symbol, data_df)
                    if model:
                        models[symbol] = model
                    else:
                        # Load existing model
                        model = ai_model_manager.load_model(symbol)
                        models[symbol] = model
                else:
                    logger.warning(f"Không đủ dữ liệu để train {symbol}")
                    models[symbol] = MockModel()
                    
            except Exception as e:
                logger.error(f"Lỗi xử lý model {symbol}: {e}")
                models[symbol] = MockModel()
        
        # Initialize trading system
        trading_system = HedgeTradingSystem(
            mt5, ai_model_manager, trade_settings, risk_manager, logger, market_analyzer
        )
        
        # Display initial information
        print("\n" + "="*80)
        print("🚀 HỆ THỐNG ĐÃ SẴN SÀNG - BẮT ĐẦU GIAO DỊCH")
        print("="*80)
        
        initial_info = mt5.get_account_info()
        print(f"💰 Số dư ban đầu: ${initial_info['balance']:.2f}")
        print(f"🎯 Symbols giao dịch: {', '.join(trading_symbols)}")
        print(f"⚖️ Risk settings: {risk_manager.config}")
        print(f"🤖 AI Settings: {trade_settings['ai_settings']}")
        print("="*80)
        print("📝 Nhấn Ctrl+C để dừng chương trình")
        print("="*80 + "\n")
        
        # Main trading loop
        cycle_count = 0
        last_report_time = time.time()
        
        try:
            while True:
                cycle_start = time.time()
                cycle_count += 1
                
                # Run trading cycle
                success = trading_system.run_trading_cycle()
                
                # Generate periodic reports
                if time.time() - last_report_time > 300:  # Every 5 minutes
                    risk_report = risk_manager.generate_risk_report()
                    print(risk_report)
                    last_report_time = time.time()
                
                # Calculate sleep time to maintain 10-second cycles
                cycle_duration = time.time() - cycle_start
                sleep_time = max(1, 10 - cycle_duration)
                time.sleep(sleep_time)
                
        except KeyboardInterrupt:
            logger.info("⏹️ Người dùng yêu cầu dừng chương trình...")
            
        except Exception as e:
            logger.error(f"❌ Lỗi nghiêm trọng trong main loop: {e}\n{traceback.format_exc()}")
            
    except Exception as e:
        logger.error(f"❌ Lỗi khởi động hệ thống: {e}\n{traceback.format_exc()}")
        
    finally:
        # Cleanup and final reports
        print("\n" + "="*80)
        print("📋 KẾT THÚC CHƯƠNG TRÌNH - BÁO CÁO CUỐI CÙNG")
        print("="*80)
        
        try:
            # Close all open positions
            open_positions = mt5.get_open_positions()
            if open_positions:
                logger.info(f"⚠️ Đang đóng {len(open_positions)} lệnh còn lại...")
                
                for position in open_positions:
                    symbol_info = mt5.get_symbol_info(position['symbol'])
                    current_price = symbol_info['bid'] if position['order_type'] == "BUY" else symbol_info['ask']
                    
                    profit = calculate_profit_loss(
                        position['entry_price'], current_price,
                        position['order_type'], position['volume'],
                        symbol_info['point'], symbol_info['tick_value']
                    )
                    
                    if mt5.close_position(position['ticket'], profit, "SYSTEM_SHUTDOWN"):
                        risk_manager.update_pnl(profit, position['symbol'], position['volume'], 'CLOSE')
            
            # Generate final reports
            final_balance = mt5.get_account_info()['balance']
            initial_balance = risk_manager.initial_balance
            net_pnl = final_balance - initial_balance
            
            print(f"\n💰 KẾT QUẢ TÀI CHÍNH:")
            print(f"   • Số dư ban đầu: ${initial_balance:.2f}")
            print(f"   • Số dư cuối cùng: ${final_balance:.2f}")
            print(f"   • Lợi nhuận/Lỗ ròng: ${net_pnl:.2f} ({net_pnl/initial_balance*100:+.2f}%)")
            
            # Trading performance report
            if hasattr(trading_system, 'trade_analyzer'):
                report = trading_system.trade_analyzer.generate_report(detailed=True)
                print(report)
                
                # Save report to file
                trading_system.trade_analyzer.save_report()
            
            # Risk management report
            risk_report = risk_manager.generate_risk_report()
            print(risk_report)
            
        except Exception as e:
            logger.error(f"❌ Lỗi khi tạo báo cáo cuối cùng: {e}")
        
        finally:
            # Disconnect
            mt5.disconnect()
            print("\n✅ Đã dừng chương trình và ngắt kết nối")
            print("="*80)

# ==============================================================================
# 8. UTILITY FUNCTIONS
# ==============================================================================

def save_config(config, filename="config.json"):
    """Save configuration to file"""
    os.makedirs(os.path.dirname(filename) if os.path.dirname(filename) else ".", exist_ok=True)
    with open(filename, "w") as f:
        json.dump(config, f, indent=2, ensure_ascii=False)
    print(f"✅ Configuration saved to {filename}")

def load_config(filename="config.json"):
    """Load configuration from file"""
    try:
        with open(filename) as f:
            return json.load(f)
    except FileNotFoundError:
        print(f"⚠️ Configuration file {filename} not found, using defaults")
        return {}

def backup_trade_data(mt5_connector):
    """Backup trade data"""
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    backup_dir = f"backups/trade_data_{timestamp}"
    
    os.makedirs(backup_dir, exist_ok=True)
    
    # Save trade history
    if hasattr(mt5_connector, 'trade_history'):
        with open(f"{backup_dir}/trade_history.json", "w") as f:
            json.dump(mt5_connector.trade_history, f, indent=2, default=str)
    
    print(f"✅ Trade data backed up to {backup_dir}")

# ==============================================================================
# 9. ENTRY POINT
# ==============================================================================

if __name__ == "__main__":
    # Create necessary directories
    for directory in ["models", "logs", "logs/trades", "reports", "backups"]:
        os.makedirs(directory, exist_ok=True)
    
    # Run main program
    main()
