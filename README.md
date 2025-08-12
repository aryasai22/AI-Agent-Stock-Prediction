# AI Agent Stock Prediction

[![Python](https://img.shields.io/badge/Python-3.12+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Streamlit](https://img.shields.io/badge/Streamlit-Web%20App-red.svg)](https://streamlit.io/)

A comprehensive AI-powered stock prediction and trading system that combines classical technical analysis with advanced AI agents for enhanced market analysis and decision-making.

## Overview

This project demonstrates the integration of multiple AI agents to enhance traditional trading strategies. It creates classical trading systems (e.g., 50/200 SMA crossovers) and then enhances them with AI agents for backtesting, analysis, and decision-making.

### Key Features

- **Multiple AI Agents**: RSI, SMA, Bollinger Bands, MACD, VWAP, and more
- **Technical Indicators**: Comprehensive library of trading indicators
- **Backtesting Framework**: Robust testing of trading strategies
- **Real-time Analysis**: Live market data analysis and alerts
- **Web Interface**: Streamlit-based user interface for easy interaction
- **Portfolio Management**: Scenario testing and risk assessment tools

## Architecture

The system is built around several key components:

- **Agents**: Specialized AI agents for different trading strategies and analysis
- **Indicators**: Technical analysis indicators and calculations
- **Backtesting**: Comprehensive testing framework for trading strategies
- **Data Retrieval**: Market data fetching and processing
- **UI Components**: Web-based interfaces for strategy execution and monitoring

## Prerequisites

- Python 3.12+
- Windows 10/11 or Ubuntu 24.04 (WSL recommended for Windows users)
- Docker Desktop (optional, for containerized deployment)
- API Keys for external services

## Installation

### Option 1: GitHub Codespace (Recommended)

The easiest way to get started is using GitHub Codespaces, which provides a pre-configured environment.

### Option 2: Local Installation

#### Windows Users

1. **Install WSL and Ubuntu 24.04**
   ```powershell
   # Run PowerShell as Administrator
   wsl --install -d Ubuntu-24.04
   ```
   - Reboot your machine
   - Create username and password when prompted

2. **Install Docker Desktop**
   - Download from [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/)
   - Configure to start on Windows boot

3. **Open Ubuntu in WSL**
   - Search for "Ubuntu" in Windows search
   - Launch Ubuntu 24.04

#### Linux/Ubuntu Users

1. **Update and install essential packages**
   ```bash
   sudo apt update && sudo apt install -y \
       software-properties-common \
       curl \
       zip \
       unzip \
       tar \
       ca-certificates \
       git \
       wget \
       build-essential \
       vim \
       jq \
       firefox \
       wslu \
       && sudo apt clean
   ```

2. **Install uv package manager**
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

3. **Install Visual Studio Code**
   - Download from [VS Code](https://code.visualstudio.com/sha/download)

4. **Clone the repository**
   ```bash
   git clone https://github.com/Rivier-Computer-Science/AI-Agent-Stock-Prediction.git
   cd AI-Agent-Stock-Prediction
   ```

5. **Set up Python environment**
   ```bash
   uv venv --python 3.12
   source .venv/bin/activate
   uv pip install -r requirements.txt
   ```

## Environment Configuration

### Required API Keys

1. **OpenAI API Key**
   - Sign up at [OpenAI Platform](https://platform.openai.com/docs/overview)
   - Used for AI agent interactions

2. **SEC API Key**
   - Sign up at [SEC API](https://sec-api.io/)
   - Free tier available for financial data

3. **Serper API Key**
   - Sign up at [Serper](https://serper.dev/)
   - Free for 2500 queries

### Set Environment Variables

**Linux/WSL:**
```bash
export OPENAI_API_KEY=sk-your-key-here
export SEC_API_API_KEY=your-sec-api-key
export SERPER_API_KEY=your-serper-api-key
```

**Windows:**
```cmd
set OPENAI_API_KEY=sk-your-key-here
set SEC_API_API_KEY=your-sec-api-key
set SERPER_API_KEY=your-serper-api-key
```

### Browser Configuration

**Windows WSL users:**
```bash
sudo apt install wslu
echo 'export BROWSER=wsluview' >> ~/.bashrc
# or for Bokeh specifically:
echo 'export BOKEH_BROWSER=wsluview' >> ~/.bashrc
```

**Linux users:**
```bash
echo 'export BOKEH_BROWSER=firefox' >> ~/.bashrc
```

### Selenium Setup

1. Download [ChromeDriver](https://googlechromelabs.github.io/chrome-for-testing/#stable)
2. Place in a `chromedriver` folder in the root directory
3. Ensure ChromeDriver version matches your Chrome browser version

## Usage

### Running the Application

**Streamlit Interface:**
```bash
cd src/Backtesting
uv run streamlit run backtest_adx.py
```

**Direct Python Execution:**
```bash
uv run python -m src.UI.gap
```

### Available Trading Strategies

The system includes multiple trading strategies and indicators:

- **Trend Following**: SMA crossovers, trend analysis
- **Momentum**: RSI, MACD, CCI indicators
- **Volatility**: Bollinger Bands, ATR, Donchian Channels
- **Pattern Recognition**: Fibonacci retracements, Ichimoku, Gann analysis
- **Sentiment Analysis**: News analysis and market sentiment
- **Risk Management**: Portfolio risk assessment and correlation analysis

### Example: Bollinger Bands Strategy

```bash
cd src/UI
uv run python bollinger_main.py
```

### Example: MACD Analysis

```bash
cd src/UI
uv run python macd_main.py
```

## Project Structure

```
AI_AGENT_STOCK_PREDICTION/
├── src/
│   ├── Agents/                 # AI agent implementations
│   │   ├── Agent_Indicators/   # Technical indicator agents
│   │   ├── Analysis/           # Research and analysis agents
│   │   ├── Bollinger_agent/    # Bollinger Bands strategy
│   │   ├── MACD/               # MACD analysis agents
│   │   └── Timing_Trading_Agents/ # Entry/exit timing
│   ├── Backtesting/            # Strategy testing framework
│   ├── Data_Retrieval/         # Market data fetching
│   ├── Indicators/             # Technical indicators
│   ├── Model/                  # ML models (LSTM, RNN, BiLSTM)
│   ├── Tools/                  # Utility tools and helpers
│   └── UI/                     # Web interfaces and applications
├── requirements.txt             # Python dependencies
└── README.md                   # This file
```

## AI Agents Overview

### Technical Analysis Agents
- **RSI Agent**: Relative Strength Index analysis and divergence detection
- **SMA Agent**: Simple Moving Average crossover strategies
- **Bollinger Agent**: Volatility-based trading strategies
- **MACD Agent**: Momentum and trend analysis
- **VWAP Agent**: Volume-weighted average price analysis

### Research and Analysis Agents
- **Research Analyst**: Market research and fundamental analysis
- **Sentiment Analysis**: News sentiment and market mood analysis
- **Correlation Analysis**: Inter-market correlation detection
- **Risk Assessment**: Portfolio risk evaluation and management

### Decision Support Agents
- **Timing Agents**: Optimal entry and exit timing
- **Portfolio Agents**: Portfolio optimization and scenario testing
- **Alert Agents**: Market condition monitoring and notifications

## Backtesting Capabilities

The system provides comprehensive backtesting for:
- Multiple timeframes and instruments
- Risk-adjusted performance metrics
- Drawdown analysis
- Sharpe ratio and other risk metrics
- Comparative analysis between AI-enhanced and classical strategies

## Contributing

This project is part of Rivier University COMP-699 Professional Seminar student projects. Contributions are welcome from the academic community.

### Development Setup

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## Documentation

- **API Documentation**: See individual agent files for detailed usage
- **Examples**: Check the `src/UI/` directory for working examples
- **Testing**: Use the `src/Backtesting/` directory for strategy validation

## Troubleshooting

### Common Issues

1. **ChromeDriver Version Mismatch**
   - Ensure ChromeDriver version matches your Chrome browser
   - Check Chrome version: Help → About Chrome

2. **API Key Issues**
   - Verify environment variables are set correctly
   - Check API key validity and quotas

3. **WSL Browser Issues**
   - Install wslu: `sudo apt install wslu`
   - Set browser environment variable

4. **Python Environment**
   - Ensure you're using Python 3.12+
   - Activate virtual environment: `source .venv/bin/activate`

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Rivier University Computer Science Department
- COMP-699 Professional Seminar participants
- Open source community contributors

## Support

For questions and support:
- Check the troubleshooting section above
- Review the example applications in `src/UI/`
- Examine the backtesting results for strategy validation

---

**Note**: This is an educational project demonstrating AI integration with traditional trading systems. Always perform your own research and consider consulting with financial professionals before making investment decisions.
