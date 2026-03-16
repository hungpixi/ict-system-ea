# 🎯 ICT System EA v2.0

> Expert Advisor MT5 dựa trên Inner Circle Trader concepts — được thiết kế cho The5%ers Prop Firm.

[![Live Demo](https://img.shields.io/badge/Landing_Page-Live_Demo-f0b90b?style=for-the-badge)](https://hungpixi.github.io/ict-system-ea/)
[![MT5](https://img.shields.io/badge/Platform-MetaTrader_5-blue?style=for-the-badge)](https://www.metatrader5.com/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

## 📈 Backtest Results

| Metric | Value |
|--------|-------|
| **Profit Factor** | 2.56 |
| **Net Profit** | +$1,391 / $5,000 (27.8%) |
| **Win Rate** | 81.4% Long · 70.6% Short |
| **Max Drawdown** | 2.41% equity |
| **Sharpe Ratio** | 29.39 |
| **LR Correlation** | 0.99 |
| **Total Trades** | 185 |
| **Max Consecutive Loss** | 2 trades |

### Equity Curve
![Equity Curve](docs/img/equity-curve.png)

### Statistics  
![Backtest Stats](docs/img/backtest-stats.png)

### MFE/MAE Analysis
![MFE MAE](docs/img/mfe-mae.png)

---

## 🧠 Quá Trình Tư Duy

### Vấn đề
Đa số EA trên thị trường dùng **lagging indicators** (RSI, MACD, Bollinger Bands...) — chạy theo giá, không đọc được ý đồ Smart Money.

### Giải pháp
Encode **ICT framework** — một phương pháp đọc order flow thực sự — thành 7 modules tách biệt, kết hợp bằng **confluence engine**.

### Điểm khác biệt
| So với EA thông thường | ICT System EA |
|------------------------|---------------|
| RSI/MACD (lagging) | Market Structure + CISD (leading) |
| Fixed SL/TP | Dynamic SL theo OB/Swing + cap 400pts |
| No exit management | 5-step exit: BE → Partial → Trail → Timeout |
| No prop firm rules | The5%ers compliant (DD, daily limit, consecutive loss) |
| "Set and forget" | Mindset rules encoded (2 loss = stop) |

### OHLC/OLHC — Weapon chính
Trọng số ×2 trong confluence engine. Empirical evidence cho thấy:
- Ngày **OHLC** (Open→High→Low→Close): bearish bias
- Ngày **OLHC** (Open→Low→High→Close): bullish bias

Đây là khám phá quan trọng nhất của ICT mà ít EA nào implement đúng.

---

## 📐 7 ICT Modules

```
┌─────────────────────────────────────────────┐
│          CONFLUENCE ENGINE (≥3)              │
├──────────┬──────────┬──────────┬────────────┤
│ Market   │ PDA      │ FVG/OB   │ OHLC/OLHC  │
│Structure │ Zone     │ Detect   │ Daily Bias  │
│ (×1)     │ (×1)     │ (×1)     │ (×2 weight) │
├──────────┼──────────┼──────────┼────────────┤
│ SMT      │ PSP      │Liquidity │            │
│Divergence│ Sessions │BSL/SSL   │            │
│ (×1)     │ (×1)     │ (×1)     │            │
└──────────┴──────────┴──────────┴────────────┘
```

1. **Market Structure** — Swing detection, BOS/CHoCH/CISD, trend H1
2. **PDA** — Premium/Discount zones, equilibrium, auto-fallback khi swing = 0
3. **FVG & Order Block** — Fair Value Gaps + OB detection từ candle absorption
4. **SMT Divergence** — XAUUSD vs DXY (auto-detect symbol name trên 9+ brokers)
5. **PSP** — Previous Session Price levels (Asian/London/NY)
6. **Liquidity** — BSL/SSL, Equal Highs/Lows, Sweep detection
7. **OHLC/OLHC Bias** — Daily candle pattern analysis (×2 weight)

---

## 🛡️ Exit Strategy (5 Steps)

```
Entry → [0.5R] Breakeven → [1R] Partial 50% → [100pts] Trailing 30pts → [2h timeout] Force close
```

| Step | Trigger | Action |
|------|---------|--------|
| 1 | Entry | SL cap max 400 points |
| 2 | 0.5R profit | Dời SL về entry + 5pts |
| 3 | 1R profit | Đóng 50% volume, lock lãi |
| 4 | 100pts profit | Trailing stop, step 30pts |
| 5 | 2h nếu lỗ | Force close — không gồng |

---

## 🚦 Prop Firm Compliance (The5%ers)

- ✅ Max SL 2% account per trade
- ✅ Daily loss limit 2% (firm cho 5%)
- ✅ Max DD kill switch 5% (firm cho 10%)
- ✅ 2 consecutive losses → dừng trong ngày
- ✅ Max 3 trades/day
- ✅ Daily profit target 1.5%

---

## ⚡ Cài Đặt

```bash
# 1. Copy file vào MT5
copy ICT_SystemEA_v2.mq5 → MQL5/Experts/

# 2. Compile trong MetaEditor (F7)
# 0 errors, 0 warnings

# 3. Kéo lên chart XAUUSD M5
# Cấu hình: AutoTrade=true, MinConfluence=3, RiskPercent=0.5
```

---

## 🔮 Hướng Đi Tương Lai

- [ ] Multi-symbol support (DXY, EURUSD, US30)
- [ ] Machine Learning optimization cho MinConfluence & SL/TP
- [ ] News filter integration (Forex Factory API)
- [ ] Telegram signal bot
- [ ] Walk-forward optimization framework
- [ ] Multi-timeframe confluence (H4 + H1 + M5)

---

## 🤖 Bạn muốn Bot Trading tương tự?

| Bạn cần | Chúng tôi đã làm ✅ |
|---------|---------------------|
| Bot trade theo ICT system | ICT System EA v2.0 |
| EA cho prop firm | The5%ers compliant |
| Risk management tự động | Kill switch + partial close |
| Backtest & optimize | PF 2.56, Sharpe 29.39 |

<div align="center">

### 👉 Liên hệ ngay

[![Demo](https://img.shields.io/badge/🌐_Yêu_cầu_Demo-comarai.com-f0b90b?style=for-the-badge)](https://comarai.com)
[![Zalo](https://img.shields.io/badge/💬_Zalo-0834422439-blue?style=for-the-badge)](https://zalo.me/0834422439)
[![Email](https://img.shields.io/badge/📧_Email-Contact-green?style=for-the-badge)](mailto:hungphamphunguyen@gmail.com)

---

**[Comarai](https://comarai.com)** — Companion for Marketing & AI Automation Agency

🤝 Em Sale · ✍️ Em Content · 📢 Em Marketing · 📈 Em Trade

*"Không cần 100 strategy. Chỉ cần 1 system đúng, trade đúng plan, đúng tâm lý."*

</div>

---

<p align="center">
  <sub>Built with ❤️ by <a href="https://github.com/hungpixi">hungpixi</a> — <a href="https://comarai.com">Comarai.com</a></sub>
</p>
