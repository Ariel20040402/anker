<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Anker Soundcore - AI智能耳机仿真系统</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;900&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary-color: #00D4FF;
            --secondary-color: #7B2DFF;
            --accent-color: #FF2E63;
            --bg-dark: #0A0E27;
            --bg-darker: #050816;
            --text-primary: #FFFFFF;
            --text-secondary: #B4B4B4;
            --gradient-1: linear-gradient(135deg, #00D4FF 0%, #7B2DFF 100%);
            --gradient-2: linear-gradient(135deg, #7B2DFF 0%, #FF2E63 100%);
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background: var(--bg-darker);
            color: var(--text-primary);
            overflow-x: hidden;
            min-height: 100vh;
        }

        .background-grid {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: 
                linear-gradient(rgba(0, 212, 255, 0.03) 1px, transparent 1px),
                linear-gradient(90deg, rgba(0, 212, 255, 0.03) 1px, transparent 1px);
            background-size: 50px 50px;
            pointer-events: none;
            z-index: 0;
        }

        .glow-orb {
            position: fixed;
            width: 600px;
            height: 600px;
            border-radius: 50%;
            filter: blur(150px);
            opacity: 0.3;
            pointer-events: none;
            z-index: 0;
        }

        .glow-orb-1 {
            top: -200px;
            right: -200px;
            background: var(--primary-color);
            animation: float 8s ease-in-out infinite;
        }

        .glow-orb-2 {
            bottom: -200px;
            left: -200px;
            background: var(--secondary-color);
            animation: float 10s ease-in-out infinite reverse;
        }

        @keyframes float {
            0%, 100% { transform: translate(0, 0); }
            50% { transform: translate(30px, 30px); }
        }

        header {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            z-index: 1000;
            background: rgba(10, 14, 39, 0.8);
            backdrop-filter: blur(20px);
            border-bottom: 1px solid rgba(0, 212, 255, 0.1);
        }

        .header-content {
            max-width: 1400px;
            margin: 0 auto;
            padding: 1rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 1rem;
            font-size: 1.5rem;
            font-weight: 700;
            letter-spacing: -0.02em;
        }

        .logo-icon {
            width: 40px;
            height: 40px;
            background: var(--gradient-1);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
        }

        nav {
            display: flex;
            gap: 0.5rem;
        }

        .nav-item {
            padding: 0.75rem 1.5rem;
            background: transparent;
            border: 1px solid transparent;
            border-radius: 12px;
            color: var(--text-secondary);
            font-size: 0.9rem;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .nav-item:hover {
            color: var(--text-primary);
            background: rgba(0, 212, 255, 0.1);
            border-color: rgba(0, 212, 255, 0.3);
        }

        .nav-item.active {
            color: var(--text-primary);
            background: rgba(0, 212, 255, 0.15);
            border-color: var(--primary-color);
        }

        .nav-item.active::before {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 60%;
            height: 2px;
            background: var(--gradient-1);
            border-radius: 2px;
        }

        main {
            position: relative;
            z-index: 1;
            padding-top: 80px;
            min-height: 100vh;
        }

        .module {
            display: none;
            padding: 3rem 2rem;
            max-width: 1400px;
            margin: 0 auto;
            animation: fadeIn 0.5s ease;
        }

        .module.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .module-header {
            margin-bottom: 3rem;
        }

        .module-title {
            font-size: 3rem;
            font-weight: 900;
            letter-spacing: -0.03em;
            margin-bottom: 1rem;
            background: var(--gradient-1);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .module-subtitle {
            font-size: 1.2rem;
            color: var(--text-secondary);
            font-weight: 300;
        }

        .earphone-display {
            display: flex;
            gap: 4rem;
            align-items: center;
            margin: 3rem 0;
        }

        .earphone-visual {
            flex: 1;
            position: relative;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 500px;
        }

        .earphone-3d {
            width: 300px;
            height: 300px;
            position: relative;
            animation: rotate3d 20s linear infinite;
        }

        @keyframes rotate3d {
            from { transform: rotateY(0deg); }
            to { transform: rotateY(360deg); }
        }

        .earphone-body {
            width: 100%;
            height: 100%;
            background: linear-gradient(145deg, #1a1a2e, #16213e);
            border-radius: 50% 50% 45% 45%;
            position: relative;
            box-shadow: 
                0 20px 60px rgba(0, 0, 0, 0.5),
                inset 0 -10px 30px rgba(0, 212, 255, 0.1),
                inset 0 10px 30px rgba(123, 45, 255, 0.1);
        }

        .earphone-body::before {
            content: '';
            position: absolute;
            top: 20%;
            left: 50%;
            transform: translateX(-50%);
            width: 60%;
            height: 30%;
            background: radial-gradient(ellipse, rgba(0, 212, 255, 0.3), transparent);
            border-radius: 50%;
            animation: pulse 2s ease-in-out infinite;
        }

        @keyframes pulse {
            0%, 100% { opacity: 0.5; }
            50% { opacity: 1; }
        }

        .earphone-led {
            position: absolute;
            top: 15%;
            left: 50%;
            transform: translateX(-50%);
            width: 8px;
            height: 8px;
            background: var(--primary-color);
            border-radius: 50%;
            box-shadow: 0 0 20px var(--primary-color);
            animation: blink 1.5s ease-in-out infinite;
        }

        @keyframes blink {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.3; }
        }

        .earphone-info {
            flex: 1;
        }

        .info-card {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 20px;
            padding: 2rem;
            margin-bottom: 1.5rem;
            backdrop-filter: blur(10px);
            transition: all 0.3s ease;
        }

        .info-card:hover {
            background: rgba(255, 255, 255, 0.05);
            border-color: rgba(0, 212, 255, 0.3);
            transform: translateY(-5px);
        }

        .info-card-title {
            font-size: 1.1rem;
            font-weight: 600;
            margin-bottom: 1rem;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .info-card-title .icon {
            width: 24px;
            height: 24px;
            background: var(--gradient-1);
            border-radius: 6px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.8rem;
        }

        .status-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 1rem;
        }

        .status-item {
            padding: 1rem;
            background: rgba(0, 212, 255, 0.05);
            border-radius: 12px;
            border: 1px solid rgba(0, 212, 255, 0.1);
        }

        .status-label {
            font-size: 0.85rem;
            color: var(--text-secondary);
            margin-bottom: 0.5rem;
        }

        .status-value {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--primary-color);
        }

        .progress-bar {
            width: 100%;
            height: 8px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 4px;
            overflow: hidden;
            margin-top: 0.5rem;
        }

        .progress-fill {
            height: 100%;
            background: var(--gradient-1);
            border-radius: 4px;
            transition: width 0.5s ease;
        }

        .action-buttons {
            display: flex;
            gap: 1rem;
            margin-top: 2rem;
        }

        .btn {
            padding: 1rem 2rem;
            border: none;
            border-radius: 12px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .btn-primary {
            background: var(--gradient-1);
            color: white;
            box-shadow: 0 10px 30px rgba(0, 212, 255, 0.3);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(0, 212, 255, 0.4);
        }

        .btn-secondary {
            background: rgba(255, 255, 255, 0.1);
            color: white;
            border: 1px solid rgba(255, 255, 255, 0.2);
        }

        .btn-secondary:hover {
            background: rgba(255, 255, 255, 0.15);
            border-color: rgba(255, 255, 255, 0.3);
        }

        .waveform {
            width: 100%;
            height: 150px;
            background: rgba(0, 212, 255, 0.05);
            border-radius: 20px;
            border: 1px solid rgba(0, 212, 255, 0.2);
            position: relative;
            overflow: hidden;
            margin: 2rem 0;
        }

        .waveform-bars {
            display: flex;
            align-items: center;
            justify-content: center;
            height: 100%;
            gap: 3px;
            padding: 0 2rem;
        }

        .waveform-bar {
            width: 4px;
            background: var(--gradient-1);
            border-radius: 2px;
            animation: wave 1s ease-in-out infinite;
        }

        @keyframes wave {
            0%, 100% { height: 20%; }
            50% { height: 80%; }
        }

        .ai-processing {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 2rem;
            margin: 2rem 0;
        }

        .ai-step {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 20px;
            padding: 2rem;
            text-align: center;
            position: relative;
        }

        .ai-step-icon {
            width: 60px;
            height: 60px;
            background: var(--gradient-1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 1rem;
            font-size: 1.5rem;
        }

        .ai-step-title {
            font-size: 1.2rem;
            font-weight: 600;
            margin-bottom: 0.5rem;
        }

        .ai-step-desc {
            font-size: 0.9rem;
            color: var(--text-secondary);
        }

        .result-card {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 20px;
            padding: 2rem;
            margin-bottom: 1.5rem;
        }

        .result-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1rem;
        }

        .result-type {
            padding: 0.5rem 1rem;
            background: rgba(0, 212, 255, 0.1);
            border-radius: 8px;
            font-size: 0.85rem;
            color: var(--primary-color);
        }

        .result-content {
            font-size: 1.1rem;
            line-height: 1.8;
            color: var(--text-primary);
        }

        .performance-metrics {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 1.5rem;
            margin: 2rem 0;
        }

        .metric-card {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 16px;
            padding: 1.5rem;
            text-align: center;
        }

        .metric-value {
            font-size: 2.5rem;
            font-weight: 900;
            background: var(--gradient-1);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: 0.5rem;
        }

        .metric-label {
            font-size: 0.9rem;
            color: var(--text-secondary);
        }

        .chart-container {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 20px;
            padding: 2rem;
            margin: 2rem 0;
        }

        .chart-title {
            font-size: 1.2rem;
            font-weight: 600;
            margin-bottom: 1.5rem;
        }

        .chart-bars {
            display: flex;
            align-items: flex-end;
            gap: 1rem;
            height: 200px;
            padding: 1rem 0;
        }

        .chart-bar {
            flex: 1;
            background: var(--gradient-1);
            border-radius: 8px 8px 0 0;
            position: relative;
            transition: all 0.3s ease;
        }

        .chart-bar:hover {
            opacity: 0.8;
        }

        .chart-bar-label {
            position: absolute;
            bottom: -2rem;
            left: 50%;
            transform: translateX(-50%);
            font-size: 0.75rem;
            color: var(--text-secondary);
            white-space: nowrap;
        }

        .connection-animation {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 3rem;
            margin: 3rem 0;
        }

        .device-icon {
            width: 120px;
            height: 120px;
            background: rgba(255, 255, 255, 0.05);
            border: 2px solid rgba(0, 212, 255, 0.3);
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3rem;
            position: relative;
        }

        .connection-line {
            width: 100px;
            height: 4px;
            background: linear-gradient(90deg, var(--primary-color), var(--secondary-color));
            position: relative;
            border-radius: 2px;
        }

        .connection-line::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 0;
            width: 20px;
            height: 20px;
            background: var(--primary-color);
            border-radius: 50%;
            transform: translateY(-50%);
            animation: moveDot 2s linear infinite;
        }

        @keyframes moveDot {
            from { left: 0; }
            to { left: calc(100% - 20px); }
        }

        .alert-banner {
            background: rgba(255, 46, 99, 0.1);
            border: 1px solid rgba(255, 46, 99, 0.3);
            border-radius: 12px;
            padding: 1rem 1.5rem;
            margin: 1rem 0;
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .alert-icon {
            width: 40px;
            height: 40px;
            background: var(--accent-color);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .alert-content {
            flex: 1;
        }

        .alert-title {
            font-weight: 600;
            margin-bottom: 0.25rem;
        }

        .alert-desc {
            font-size: 0.9rem;
            color: var(--text-secondary);
        }

        @media (max-width: 1024px) {
            .earphone-display {
                flex-direction: column;
            }

            .ai-processing {
                grid-template-columns: 1fr;
            }

            .performance-metrics {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 768px) {
            nav {
                display: none;
            }

            .module-title {
                font-size: 2rem;
            }

            .status-grid {
                grid-template-columns: 1fr;
            }

            .performance-metrics {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="background-grid"></div>
    <div class="glow-orb glow-orb-1"></div>
    <div class="glow-orb glow-orb-2"></div>

    <header>
        <div class="header-content">
            <div class="logo">
                <div class="logo-icon">🎧</div>
                <span>Anker Soundcore</span>
            </div>
            <nav>
                <button class="nav-item active" data-module="connection">设备连接</button>
                <button class="nav-item" data-module="status">状态监控</button>
                <button class="nav-item" data-module="voice">语音采集</button>
                <button class="nav-item" data-module="ai">AI处理</button>
                <button class="nav-item" data-module="result">结果展示</button>
                <button class="nav-item" data-module="report">性能报告</button>
            </nav>
        </div>
    </header>

    <main>
        <!-- 模块1: 设备发现与连接 -->
        <section class="module active" id="connection">
            <div class="module-header">
                <h1 class="module-title">设备发现与连接</h1>
                <p class="module-subtitle">通过蓝牙或WiFi连接您的Anker智能耳机</p>
            </div>

            <div class="connection-animation">
                <div class="device-icon">📱</div>
                <div class="connection-line"></div>
                <div class="device-icon">🎧</div>
            </div>

            <div class="earphone-display">
                <div class="earphone-visual">
                    <div class="earphone-3d">
                        <div class="earphone-body">
                            <div class="earphone-led"></div>
                        </div>
                    </div>
                </div>
                <div class="earphone-info">
                    <div class="info-card">
                        <div class="info-card-title">
                            <span class="icon">📡</span>
                            连接方式
                        </div>
                        <div class="status-grid">
                            <div class="status-item">
                                <div class="status-label">蓝牙状态</div>
                                <div class="status-value">已配对</div>
                            </div>
                            <div class="status-item">
                                <div class="status-label">信号强度</div>
                                <div class="status-value">-42dBm</div>
                            </div>
                        </div>
                    </div>

                    <div class="info-card">
                        <div class="info-card-title">
                            <span class="icon">⚙️</span>
                            设备信息
                        </div>
                        <div class="status-grid">
                            <div class="status-item">
                                <div class="status-label">设备名称</div>
                                <div class="status-value" style="font-size: 1rem;">Soundcore Liberty 4</div>
                            </div>
                            <div class="status-item">
                                <div class="status-label">固件版本</div>
                                <div class="status-value" style="font-size: 1rem;">v3.2.1</div>
                            </div>
                        </div>
                    </div>

                    <div class="action-buttons">
                        <button class="btn btn-primary" onclick="connectDevice()">连接设备</button>
                        <button class="btn btn-secondary" onclick="disconnectDevice()">断开连接</button>
                    </div>
                </div>
            </div>
        </section>

        <!-- 模块2: 状态监控 -->
        <section class="module" id="status">
            <div class="module-header">
                <h1 class="module-title">状态监控</h1>
                <p class="module-subtitle">实时监控耳机状态，及时发现异常</p>
            </div>

            <div class="alert-banner">
                <div class="alert-icon">⚠️</div>
                <div class="alert-content">
                    <div class="alert-title">低电量警告</div>
                    <div class="alert-desc">左耳机电量低于20%，建议尽快充电</div>
                </div>
            </div>

            <div class="earphone-display">
                <div class="earphone-visual">
                    <div class="earphone-3d">
                        <div class="earphone-body">
                            <div class="earphone-led"></div>
                        </div>
                    </div>
                </div>
                <div class="earphone-info">
                    <div class="info-card">
                        <div class="info-card-title">
                            <span class="icon">🔋</span>
                            电量状态
                        </div>
                        <div class="status-grid">
                            <div class="status-item">
                                <div class="status-label">左耳机</div>
                                <div class="status-value" id="leftBattery">18%</div>
                                <div class="progress-bar">
                                    <div class="progress-fill" style="width: 18%; background: var(--accent-color);"></div>
                                </div>
                            </div>
                            <div class="status-item">
                                <div class="status-label">右耳机</div>
                                <div class="status-value" id="rightBattery">65%</div>
                                <div class="progress-bar">
                                    <div class="progress-fill" style="width: 65%;"></div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <div class="info-card">
                        <div class="info-card-title">
                            <span class="icon">📶</span>
                            信号与温度
                        </div>
                        <div class="status-grid">
                            <div class="status-item">
                                <div class="status-label">蓝牙信号</div>
                                <div class="status-value">强</div>
                            </div>
                            <div class="status-item">
                                <div class="status-label">设备温度</div>
                                <div class="status-value">32°C</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 模块3: 语音采集 -->
        <section class="module" id="voice">
            <div class="module-header">
                <h1 class="module-title">语音采集</h1>
                <p class="module-subtitle">发起语音输入，体验高品质录音</p>
            </div>

            <div class="earphone-display">
                <div class="earphone-visual">
                    <div class="earphone-3d">
                        <div class="earphone-body">
                            <div class="earphone-led"></div>
                        </div>
                    </div>
                </div>
                <div class="earphone-info">
                    <div class="info-card">
                        <div class="info-card-title">
                            <span class="icon">🎙️</span>
                            录音控制
                        </div>
                        <div class="action-buttons">
                            <button class="btn btn-primary" id="recordBtn" onclick="toggleRecording()">开始录音</button>
                            <button class="btn btn-secondary" onclick="clearRecording()">清除录音</button>
                        </div>
                    </div>

                    <div class="waveform">
                        <div class="waveform-bars" id="waveformBars">
                        </div>
                    </div>

                    <div class="info-card">
                        <div class="info-card-title">
                            <span class="icon">📊</span>
                            音质参数
                        </div>
                        <div class="status-grid">
                            <div class="status-item">
                                <div class="status-label">采样率</div>
                                <div class="status-value" style="font-size: 1.2rem;">48kHz</div>
                            </div>
                            <div class="status-item">
                                <div class="status-label">降噪等级</div>
                                <div class="status-value" style="font-size: 1.2rem;">高</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 模块4: AI处理 -->
        <section class="module" id="ai">
            <div class="module-header">
                <h1 class="module-title">AI处理</h1>
                <p class="module-subtitle">语音转写、翻译、摘要智能处理</p>
            </div>

            <div class="ai-processing">
                <div class="ai-step">
                    <div class="ai-step-icon">📝</div>
                    <div class="ai-step-title">语音转写</div>
                    <div class="ai-step-desc">实时将语音转换为文本</div>
                    <div class="progress-bar" style="margin-top: 1rem;">
                        <div class="progress-fill" style="width: 100%;"></div>
                    </div>
                </div>
                <div class="ai-step">
                    <div class="ai-step-icon">🌐</div>
                    <div class="ai-step-title">智能翻译</div>
                    <div class="ai-step-desc">支持多语言实时翻译</div>
                    <div class="progress-bar" style="margin-top: 1rem;">
                        <div class="progress-fill" style="width: 75%;"></div>
                    </div>
                </div>
                <div class="ai-step">
                    <div class="ai-step-icon">📄</div>
                    <div class="ai-step-title">内容摘要</div>
                    <div class="ai-step-desc">AI智能提取关键信息</div>
                    <div class="progress-bar" style="margin-top: 1rem;">
                        <div class="progress-fill" style="width: 60%;"></div>
                    </div>
                </div>
            </div>

            <div class="info-card">
                <div class="info-card-title">
                    <span class="icon">🧠</span>
                    AI理解置信度
                </div>
                <div class="status-grid">
                    <div class="status-item">
                        <div class="status-label">语义理解</div>
                        <div class="status-value">94%</div>
                        <div class="progress-bar">
                            <div class="progress-fill" style="width: 94%;"></div>
                        </div>
                    </div>
                    <div class="status-item">
                        <div class="status-label">意图识别</div>
                        <div class="status-value">89%</div>
                        <div class="progress-bar">
                            <div class="progress-fill" style="width: 89%;"></div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 模块5: 结果展示 -->
        <section class="module" id="result">
            <div class="module-header">
                <h1 class="module-title">结果展示</h1>
                <p class="module-subtitle">转写文本、翻译对照、摘要卡片</p>
            </div>

            <div class="result-card">
                <div class="result-header">
                    <div class="info-card-title">
                        <span class="icon">📝</span>
                        语音转写结果
                    </div>
                    <div class="result-type">中文</div>
                </div>
                <div class="result-content">
                    "今天天气真不错，我想去公园散步，顺便买一杯咖啡。"
                </div>
            </div>

            <div class="result-card">
                <div class="result-header">
                    <div class="info-card-title">
                        <span class="icon">🌐</span>
                        翻译对照
                    </div>
                    <div class="result-type">英文</div>
                </div>
                <div class="result-content">
                    "The weather is really nice today, I want to go for a walk in the park and buy a cup of coffee."
                </div>
            </div>

            <div class="result-card">
                <div class="result-header">
                    <div class="info-card-title">
                        <span class="icon">📄</span>
                        智能摘要
                    </div>
                    <div class="result-type">关键信息</div>
                </div>
                <div class="result-content">
                    用户计划在好天气时去公园散步并购买咖啡。
                </div>
            </div>
        </section>

        <!-- 模块6: 性能报告 -->
        <section class="module" id="report">
            <div class="module-header">
                <h1 class="module-title">性能报告</h1>
                <p class="module-subtitle">响应时间、识别准确率、体验分析</p>
            </div>

            <div class="performance-metrics">
                <div class="metric-card">
                    <div class="metric-value">0.8s</div>
                    <div class="metric-label">平均响应时间</div>
                </div>
                <div class="metric-card">
                    <div class="metric-value">96.5%</div>
                    <div class="metric-label">识别准确率</div>
                </div>
                <div class="metric-card">
                    <div class="metric-value">4.8</div>
                    <div class="metric-label">用户满意度</div>
                </div>
                <div class="metric-card">
                    <div class="metric-value">2.3k</div>
                    <div class="metric-label">今日交互次数</div>
                </div>
            </div>

            <div class="chart-container">
                <div class="chart-title">24小时响应时间趋势</div>
                <div class="chart-bars">
                    <div class="chart-bar" style="height: 60%;"><span class="chart-bar-label">0时</span></div>
                    <div class="chart-bar" style="height: 45%;"><span class="chart-bar-label">4时</span></div>
                    <div class="chart-bar" style="height: 70%;"><span class="chart-bar-label">8时</span></div>
                    <div class="chart-bar" style="height: 85%;"><span class="chart-bar-label">12时</span></div>
                    <div class="chart-bar" style="height: 90%;"><span class="chart-bar-label">16时</span></div>
                    <div class="chart-bar" style="height: 75%;"><span class="chart-bar-label">20时</span></div>
                </div>
            </div>

            <div class="info-card">
                <div class="info-card-title">
                    <span class="icon">📈</span>
                    体验分析
                </div>
                <div class="status-grid">
                    <div class="status-item">
                        <div class="status-label">语音唤醒率</div>
                        <div class="status-value">98.2%</div>
                        <div class="progress-bar">
                            <div class="progress-fill" style="width: 98.2%;"></div>
                        </div>
                    </div>
                    <div class="status-item">
                        <div class="status-label">指令完成率</div>
                        <div class="status-value">94.7%</div>
                        <div class="progress-bar">
                            <div class="progress-fill" style="width: 94.7%;"></div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <script>
        const navItems = document.querySelectorAll('.nav-item');
        const modules = document.querySelectorAll('.module');

        navItems.forEach(item => {
            item.addEventListener('click', () => {
                const targetModule = item.dataset.module;

                navItems.forEach(nav => nav.classList.remove('active'));
                item.classList.add('active');

                modules.forEach(module => {
                    module.classList.remove('active');
                    if (module.id === targetModule) {
                        module.classList.add('active');
                    }
                });
            });
        });

        function connectDevice() {
            const btn = event.target;
            btn.textContent = '连接中...';
            setTimeout(() => {
                btn.textContent = '已连接 ✓';
                btn.style.background = 'linear-gradient(135deg, #10B981 0%, #059669 100%)';
            }, 1500);
        }

        function disconnectDevice() {
            const connectBtn = document.querySelector('.btn-primary');
            connectBtn.textContent = '连接设备';
            connectBtn.style.background = 'linear-gradient(135deg, #00D4FF 0%, #7B2DFF 100%)';
        }

        let isRecording = false;
        let waveformInterval;

        function toggleRecording() {
            const btn = document.getElementById('recordBtn');
            const waveformBars = document.getElementById('waveformBars');

            if (!isRecording) {
                isRecording = true;
                btn.textContent = '停止录音';
                btn.style.background = 'linear-gradient(135deg, #FF2E63 0%, #D91E5A 100%)';

                waveformBars.innerHTML = '';
                for (let i = 0; i < 60; i++) {
                    const bar = document.createElement('div');
                    bar.className = 'waveform-bar';
                    bar.style.animationDelay = `${i * 0.05}s`;
                    waveformBars.appendChild(bar);
                }
            } else {
                isRecording = false;
                btn.textContent = '开始录音';
                btn.style.background = 'linear-gradient(135deg, #00D4FF 0%, #7B2DFF 100%)';
                waveformBars.innerHTML = '';
            }
        }

        function clearRecording() {
            const waveformBars = document.getElementById('waveformBars');
            waveformBars.innerHTML = '';
            if (isRecording) {
                toggleRecording();
            }
        }

        function updateBattery() {
            const leftBattery = document.getElementById('leftBattery');
            const rightBattery = document.getElementById('rightBattery');

            let left = parseInt(leftBattery.textContent);
            let right = parseInt(rightBattery.textContent);

            if (left > 0) {
                leftBattery.textContent = left + '%';
            }
            if (right < 100) {
                rightBattery.textContent = right + '%';
            }
        }

        setInterval(updateBattery, 5000);
    </script>
</body>
</html>
