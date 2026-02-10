# System Architecture

## Overview

DeepAlpha Pro is designed as a local-first, privacy-centric trading terminal. The system decouples the Data Layer (Python/TqSdk) from the UI Layer (Electron/Vue3) to ensure stability and responsiveness.

## Data Flow Diagram

```mermaid
graph TD
    subgraph "External World"
        Exchange[Futures Exchanges (SHFE/DCE)]
        TqServer[TqSdk Data Server]
    end

    subgraph "Local Python Backend (Data Engine)"
        Gateway[CTP/TqSdk Gateway]
        Engine[Event Engine]
        Algo[Strategy Algo Module]
        Risk[Risk Management]
    end

    subgraph "Electron Frontend (UI Layer)"
        Socket[WebSocket Client]
        Store[Vuex State Management]
        Chart[TradingView Advanced Charts]
        Panel[Order Management Panel]
    end

    Exchange --> |Tick Data| TqServer
    TqServer --> |JSON Stream| Gateway
    Gateway --> Engine
    Engine --> |Market Data| Socket
    Socket --> Store
    Store --> Chart
    
    Panel --> |Order Request| Socket
    Socket --> |Action| Engine
    Engine --> |Pre-trade Check| Risk
    Risk --> |Order Routing| Gateway
Module Description
1. Data Gateway
Handles connection with TqSdk 2.x via WebSocket. Responsible for:
Historical Data query (K-line bars).
Real-time Tick subscription.
Account balance synchronization.
2. Risk Management
Before any order is sent to the exchange, it passes through the local risk module:
Max order size check.
Daily loss limit check.
Self-trade prevention.
3. UI Layer
Built with Vue 3 and TypeScript.
Charting: Integrated with TradingView Technical Analysis Charts for professional drawing tools.
Performance: Optimized for 60fps rendering even with high-frequency ticks.
code
Code
4.  滚动到底部，点击 **`Commit changes...`** -> **`Commit changes`**。

#### 步骤 3：简单修改 README
1.  点击 `README.md` 右侧铅笔图标。
2.  **清空**，**粘贴**：

```markdown
# Trading Brains Project Documentation 📚

Documentation center for **Trading Brains Studio** projects.

## Contents

- [System Architecture](./architecture.md) - DeepAlpha Pro Technical Design.
- [API Reference](https://www.trading-brains.com) - Internal API docs.
- [Deployment Guide](./deployment.md) - Installation steps for Windows/Linux.

## Contact

For developer access, please contact: **roy@trading-brains.com**
