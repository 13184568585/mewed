# mewed
continue
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>山东亦度合规专业化考核平台</title>
    <style>
        /* ===== 全局重置 & 基础 ===== */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: "PingFang SC", "Microsoft YaHei", "Helvetica Neue", Arial, sans-serif;
            background: #f0f4f8;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 30px 20px 20px;
            color: #2c3e50;
        }

        /* ===== 主容器 ===== */
        .container {
            max-width: 1360px;
            width: 100%;
            background: #ffffff;
            border-radius: 28px;
            box-shadow: 0 20px 60px rgba(13, 59, 102, 0.12);
            overflow: hidden;
            padding: 0 40px 40px;
        }

        /* ===== 头部 ===== */
        .header {
            background: linear-gradient(135deg, #0d3b66 0%, #1a6b8a 100%);
            margin: 0 -40px 32px;
            padding: 34px 40px 26px;
            position: relative;
            overflow: hidden;
        }

        .header::after {
            content: "⚖️";
            position: absolute;
            right: 40px;
            top: 50%;
            transform: translateY(-50%);
            font-size: 72px;
            opacity: 0.12;
            pointer-events: none;
        }

        .header-top {
            display: flex;
            align-items: center;
            gap: 16px;
            flex-wrap: wrap;
        }

        .header-logo {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .header-logo .logo-icon {
            width: 48px;
            height: 48px;
            background: rgba(255, 255, 255, 0.18);
            border-radius: 14px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 26px;
            color: #fff;
            backdrop-filter: blur(4px);
            border: 1px solid rgba(255, 255, 255, 0.20);
        }

        .header-logo .logo-text {
            color: #ffffff;
            font-size: 18px;
            font-weight: 600;
            letter-spacing: 1px;
            opacity: 0.85;
        }

        .header-title {
            flex: 1;
            text-align: center;
            color: #ffffff;
            font-size: 32px;
            font-weight: 700;
            letter-spacing: 4px;
            text-shadow: 0 2px 12px rgba(0, 0, 0, 0.15);
        }

        .header-title small {
            font-size: 16px;
            font-weight: 400;
            opacity: 0.75;
            letter-spacing: 2px;
            display: block;
            margin-top: 4px;
        }

        .header-badge {
            background: rgba(255, 255, 255, 0.15);
            padding: 6px 18px;
            border-radius: 30px;
            color: #fff;
            font-size: 13px;
            border: 1px solid rgba(255, 255, 255, 0.20);
            backdrop-filter: blur(4px);
            white-space: nowrap;
        }

        /* ===== 模块网格 ===== */
        .modules-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 28px;
            margin-top: 4px;
        }

        /* ===== 通用卡片 ===== */
        .module-card {
            background: #ffffff;
            border-radius: 20px;
            box-shadow: 0 4px 20px rgba(13, 59, 102, 0.06);
            border: 1px solid #eef2f7;
            overflow: hidden;
            transition: transform 0.25s ease, box-shadow 0.30s ease;
            display: flex;
            flex-direction: column;
        }

        .module-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 12px 40px rgba(13, 59, 102, 0.10);
        }

        /* 跨列全宽卡片 */
        .module-card.span-full {
            grid-column: 1 / -1;
        }

        .module-header {
            padding: 18px 24px 14px;
            border-bottom: 2px solid #f0f4f8;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .module-header .module-icon {
            width: 40px;
            height: 40px;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            flex-shrink: 0;
        }

        .module-header .module-icon.blue {
            background: #e8f0fe;
            color: #1a6b8a;
        }
        .module-header .module-icon.green {
            background: #e6f7ed;
            color: #1a8a5a;
        }
        .module-header .module-icon.orange {
            background: #fef3e6;
            color: #c07a2b;
        }
        .module-header .module-icon.purple {
            background: #f0eaf8;
            color: #7a4a9a;
        }
        .module-header .module-icon.gold {
            background: #fef6e6;
            color: #b87a2a;
        }

        .module-header h3 {
            font-size: 19px;
            font-weight: 700;
            color: #0d3b66;
            letter-spacing: 0.5px;
        }

        .module-body {
            padding: 22px 24px 26px;
            flex: 1;
        }

        /* ===== 模块1：培训记录 ===== */
        .training-record {
            display: flex;
            flex-direction: column;
            gap: 14px;
        }

        .record-item {
            display: flex;
            align-items: flex-start;
            gap: 14px;
            padding: 12px 16px;
            background: #f8fafc;
            border-radius: 12px;
            border-left: 4px solid #1a6b8a;
            transition: background 0.2s;
        }

        .record-item:hover {
            background: #f0f4f8;
        }

        .record-item .record-label {
            font-weight: 600;
            color: #1a6b8a;
            min-width: 72px;
            font-size: 14px;
            flex-shrink: 0;
        }

        .record-item .record-value {
            color: #2c3e50;
            font-size: 15px;
            line-height: 1.6;
        }

        .record-item .record-value strong {
            color: #0d3b66;
        }

        .record-tag {
            display: inline-block;
            background: #1a6b8a;
            color: #fff;
            font-size: 12px;
            padding: 2px 14px;
            border-radius: 20px;
            font-weight: 500;
            margin-left: 6px;
        }

        /* ===== 模块2 & 3：登录表单 ===== */
        .login-form {
            display: flex;
            flex-direction: column;
            gap: 16px;
        }

        .form-group {
            display: flex;
            flex-direction: column;
            gap: 5px;
        }

        .form-group label {
            font-size: 14px;
            font-weight: 600;
            color: #3d5166;
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .form-group label .label-icon {
            font-size: 16px;
        }

        .form-group input {
            padding: 12px 16px;
            border: 2px solid #e2e8f0;
            border-radius: 12px;
            font-size: 15px;
            font-family: inherit;
            color: #1a2a3a;
            transition: border-color 0.25s ease, box-shadow 0.25s ease;
            background: #fafcfe;
            outline: none;
        }

        .form-group input:focus {
            border-color: #1a6b8a;
            box-shadow: 0 0 0 4px rgba(26, 107, 138, 0.10);
            background: #ffffff;
        }

        .form-group input::placeholder {
            color: #a0b3c8;
            font-size: 14px;
        }

        .btn-login {
            padding: 14px 20px;
            border: none;
            border-radius: 12px;
            font-size: 16px;
            font-weight: 700;
            font-family: inherit;
            color: #ffffff;
            background: linear-gradient(135deg, #0d3b66, #1a6b8a);
            cursor: pointer;
            transition: transform 0.15s ease, box-shadow 0.25s ease, opacity 0.2s;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            letter-spacing: 1px;
            margin-top: 4px;
        }

        .btn-login:hover {
            transform: scale(1.01);
            box-shadow: 0 8px 24px rgba(13, 59, 102, 0.25);
        }

        .btn-login:active {
            transform: scale(0.97);
        }

        .btn-login .btn-icon {
            font-size: 18px;
        }

        .login-hint {
            font-size: 13px;
            color: #8a9db0;
            text-align: center;
            margin-top: 4px;
            padding: 8px 12px;
            background: #f8fafc;
            border-radius: 10px;
            border: 1px dashed #dce3ec;
        }

        .login-hint span {
            color: #1a6b8a;
            font-weight: 600;
        }

        /* ===== 模块4：毕业展示 ===== */
        .graduate-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            gap: 16px;
        }

        .graduate-card {
            background: #fafcfe;
            border-radius: 16px;
            padding: 18px 12px 16px;
            text-align: center;
            border: 1px solid #eef2f7;
            transition: transform 0.25s ease, box-shadow 0.30s ease, border-color 0.25s ease;
            cursor: default;
        }

        .graduate-card:hover {
            transform: translateY(-4px) scale(1.02);
            box-shadow: 0 8px 24px rgba(13, 59, 102, 0.08);
            border-color: #1a6b8a;
        }

        .graduate-avatar {
            width: 56px;
            height: 56px;
            border-radius: 50%;
            background: linear-gradient(135deg, #dce3ec, #c8d3e0);
            margin: 0 auto 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 26px;
            color: #3d5166;
            font-weight: 600;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.04);
        }

        .graduate-name {
            font-weight: 700;
            font-size: 16px;
            color: #0d3b66;
        }

        .graduate-cert {
            font-size: 12px;
            color: #7a8fa5;
            margin-top: 4px;
            font-family: "Courier New", monospace;
            letter-spacing: 0.5px;
        }

        .graduate-badge {
            display: inline-block;
            margin-top: 8px;
            background: #e6f7ed;
            color: #1a8a5a;
            font-size: 11px;
            padding: 2px 14px;
            border-radius: 20px;
            font-weight: 600;
        }

        .graduate-footer {
            margin-top: 18px;
            padding-top: 14px;
            border-top: 1px solid #eef2f7;
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 13px;
            color: #7a8fa5;
        }

        .graduate-footer .total {
            font-weight: 600;
            color: #0d3b66;
        }

        .graduate-footer .total span {
            font-size: 20px;
            color: #1a6b8a;
        }

        /* ===== 模块5：首席合规官（新增） ===== */
        .cco-container {
            display: flex;
            flex-wrap: wrap;
            gap: 32px;
            align-items: stretch;
        }

        .cco-profile {
            flex: 0 0 220px;
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
            padding: 12px 8px;
            background: #fafcfe;
            border-radius: 20px;
            border: 1px solid #eef2f7;
            transition: transform 0.25s ease, box-shadow 0.30s ease;
        }

        .cco-profile:hover {
            transform: translateY(-4px);
            box-shadow: 0 8px 24px rgba(13, 59, 102, 0.06);
        }

        .cco-avatar {
            width: 120px;
            height: 120px;
            border-radius: 50%;
            background: linear-gradient(145deg, #0d3b66, #1a6b8a);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 52px;
            color: #ffffff;
            box-shadow: 0 8px 28px rgba(13, 59, 102, 0.20);
            margin-bottom: 12px;
            border: 4px solid #ffffff;
            outline: 2px solid #dce3ec;
            flex-shrink: 0;
            user-select: none;
        }

        .cco-name {
            font-size: 22px;
            font-weight: 700;
            color: #0d3b66;
            line-height: 1.3;
        }

        .cco-title {
            font-size: 16px;
            font-weight: 500;
            color: #1a6b8a;
            background: #e8f0fe;
            padding: 2px 16px;
            border-radius: 30px;
            display: inline-block;
            margin-top: 4px;
        }

        .cco-bio {
            font-size: 13px;
            color: #7a8fa5;
            margin-top: 10px;
            line-height: 1.6;
            border-top: 1px dashed #eef2f7;
            padding-top: 12px;
            width: 100%;
        }

        .cco-bio span {
            display: block;
        }

        .cco-certs {
            flex: 1;
            min-width: 200px;
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .cco-certs-header {
            font-size: 15px;
            font-weight: 700;
            color: #0d3b66;
            letter-spacing: 1px;
            border-bottom: 2px solid #f0f4f8;
            padding-bottom: 10px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .cco-certs-header .cert-icon {
            font-size: 18px;
        }

        .cert-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
            gap: 12px;
        }

        .cert-item {
            background: #fafcfe;
            border: 1px solid #eef2f7;
            border-radius: 14px;
            padding: 14px 16px;
            display: flex;
            align-items: center;
            gap: 12px;
            transition: all 0.2s ease;
            cursor: default;
        }

        .cert-item:hover {
            border-color: #1a6b8a;
            background: #f5f9fe;
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(13, 59, 102, 0.06);
        }

        .cert-item .cert-emoji {
            font-size: 26px;
            flex-shrink: 0;
        }

        .cert-item .cert-info {
            display: flex;
            flex-direction: column;
        }

        .cert-item .cert-name {
            font-weight: 600;
            font-size: 14px;
            color: #0d3b66;
            line-height: 1.3;
        }

        .cert-item .cert-org {
            font-size: 12px;
            color: #8a9db0;
            margin-top: 2px;
        }

        /* ===== 页脚 ===== */
        .footer {
            margin-top: 36px;
            padding-top: 20px;
            border-top: 1px solid #eef2f7;
            text-align: center;
            font-size: 14px;
            color: #8a9db0;
            letter-spacing: 0.5px;
        }

        .footer a {
            color: #1a6b8a;
            text-decoration: none;
        }

        .footer a:hover {
            text-decoration: underline;
        }

        /* ===== Toast 提示 ===== */
        .toast {
            position: fixed;
            top: 30px;
            left: 50%;
            transform: translateX(-50%) translateY(-80px);
            background: #0d3b66;
            color: #fff;
            padding: 14px 32px;
            border-radius: 16px;
            font-size: 16px;
            font-weight: 500;
            box-shadow: 0 12px 40px rgba(13, 59, 102, 0.30);
            opacity: 0;
            transition: transform 0.45s cubic-bezier(0.34, 1.56, 0.64, 1), opacity 0.40s ease;
            z-index: 999;
            pointer-events: none;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .toast.show {
            transform: translateX(-50%) translateY(0);
            opacity: 1;
        }

        .toast .toast-icon {
            font-size: 22px;
        }

        /* ===== 响应式 ===== */
        @media (max-width: 1024px) {
            .container {
                padding: 0 24px 30px;
            }
            .header {
                margin: 0 -24px 28px;
                padding: 26px 24px 20px;
            }
            .header-title {
                font-size: 26px;
            }
            .header-title small {
                font-size: 14px;
            }
        }

        @media (max-width: 820px) {
            .modules-grid {
                grid-template-columns: 1fr 1fr;
                gap: 20px;
            }
            .header-title {
                font-size: 22px;
                letter-spacing: 2px;
            }
            .header-title small {
                font-size: 13px;
            }
            .header-logo .logo-text {
                font-size: 15px;
            }
            .header-badge {
                font-size: 12px;
                padding: 4px 14px;
            }
            .cco-profile {
                flex: 0 0 100%;
            }
            .cert-grid {
                grid-template-columns: 1fr 1fr;
            }
        }

        @media (max-width: 640px) {
            body {
                padding: 16px 12px 12px;
            }
            .container {
                padding: 0 16px 24px;
                border-radius: 18px;
            }
            .header {
                margin: 0 -16px 22px;
                padding: 20px 16px 16px;
                border-radius: 0;
            }
            .header::after {
                font-size: 48px;
                right: 16px;
            }
            .header-top {
                flex-direction: column;
                align-items: stretch;
                gap: 10px;
            }
            .header-logo {
                justify-content: center;
            }
            .header-title {
                font-size: 20px;
                letter-spacing: 1px;
            }
            .header-title small {
                font-size: 12px;
            }
            .header-badge {
                text-align: center;
                font-size: 11px;
                padding: 4px 12px;
            }

            .modules-grid {
                grid-template-columns: 1fr;
                gap: 18px;
            }

            .module-header h3 {
                font-size: 17px;
            }
            .module-body {
                padding: 16px 16px 20px;
            }

            .record-item {
                flex-direction: column;
                gap: 4px;
                padding: 12px 14px;
            }
            .record-item .record-label {
                min-width: auto;
                font-size: 13px;
            }

            .graduate-grid {
                grid-template-columns: repeat(auto-fill, minmax(130px, 1fr));
                gap: 12px;
            }

            .graduate-avatar {
                width: 46px;
                height: 46px;
                font-size: 20px;
            }

            .btn-login {
                font-size: 15px;
                padding: 12px 16px;
            }

            .footer {
                font-size: 12px;
                margin-top: 24px;
                padding-top: 16px;
            }

            .toast {
                font-size: 14px;
                padding: 12px 20px;
                width: 90%;
                top: 20px;
            }

            .cco-avatar {
                width: 100px;
                height: 100px;
                font-size: 42px;
            }
            .cco-profile {
                flex: 0 0 100%;
                padding: 16px;
            }
            .cert-grid {
                grid-template-columns: 1fr;
            }
            .cco-container {
                gap: 20px;
            }
            .cco-certs-header {
                font-size: 14px;
            }
        }

        @media (max-width: 400px) {
            .header-title {
                font-size: 17px;
            }
            .header-title small {
                font-size: 11px;
            }
            .graduate-grid {
                grid-template-columns: 1fr 1fr;
                gap: 10px;
            }
            .module-header {
                padding: 14px 16px 10px;
            }
            .module-header .module-icon {
                width: 32px;
                height: 32px;
                font-size: 16px;
            }
            .module-header h3 {
                font-size: 15px;
            }
            .cco-avatar {
                width: 80px;
                height: 80px;
                font-size: 34px;
            }
        }
    </style>
</head>
<body>

    <!-- ===== Toast 提示 ===== -->
    <div id="toast" class="toast">
        <span class="toast-icon">✅</span>
        <span id="toastMessage">操作成功</span>
    </div>

    <!-- ===== 主容器 ===== -->
    <div class="container">

        <!-- ===== 头部 ===== -->
        <header class="header">
            <div class="header-top">
                <div class="header-logo">
                    <div class="logo-icon">🏛️</div>
                    <span class="logo-text">山东亦度</span>
                </div>
                <div class="header-title">
                    合规专业化考核平台
                    <small>Compliance Professional Assessment Platform</small>
                </div>
                <span class="header-badge">📅 2026 年度</span>
            </div>
        </header>

        <!-- ===== 模块网格 ===== -->
        <div class="modules-grid">

            <!-- ===== ★ 模块1（新增，置顶）：企业首席合规官 ===== -->
            <section class="module-card span-full">
                <div class="module-header">
                    <div class="module-icon gold">🏅</div>
                    <h3>企业首席合规官</h3>
                </div>
                <div class="module-body">
                    <div class="cco-container">
                        <!-- 左侧：照片 + 基本信息 -->
                        <div class="cco-profile">
                            <div class="cco-avatar">⚖️</div>
                            <div class="cco-name">张明远 博士</div>
                            <div class="cco-title">首席合规官 (CCO)</div>
                            <div class="cco-bio">
                                <span>📧 mingyuan.zhang@yidu.com</span>
                                <span>📞 +86 531 8888 6666</span>
                                <span style="margin-top:4px; font-size:12px; color:#b0c4d8;">从业 18 年 · 合规管理专家</span>
                            </div>
                        </div>

                        <!-- 右侧：证书展示 -->
                        <div class="cco-certs">
                            <div class="cco-certs-header">
                                <span class="cert-icon">📜</span> 专业资质与证书
                            </div>
                            <div class="cert-grid">
                                <div class="cert-item">
                                    <span class="cert-emoji">🏛️</span>
                                    <div class="cert-info">
                                        <span class="cert-name">高级合规管理师</span>
                                        <span class="cert-org">中国国际贸易促进委员会</span>
                                    </div>
                                </div>
                                <div class="cert-item">
                                    <span class="cert-emoji">📘</span>
                                    <div class="cert-info">
                                        <span class="cert-name">ISO 37301 内审员</span>
                                        <span class="cert-org">中国质量认证中心</span>
                                    </div>
                                </div>
                                <div class="cert-item">
                                    <span class="cert-emoji">⚖️</span>
                                    <div class="cert-info">
                                        <span class="cert-name">上市公司独立董事资格</span>
                                        <span class="cert-org">上海证券交易所</span>
                                    </div>
                                </div>
                                <div class="cert-item">
                                    <span class="cert-emoji">🌐</span>
                                    <div class="cert-info">
                                        <span class="cert-name">国际注册合规师 (CICP)</span>
                                        <span class="cert-org">国际合规协会 (ICA)</span>
                                    </div>
                                </div>
                                <div class="cert-item">
                                    <span class="cert-emoji">📊</span>
                                    <div class="cert-info">
                                        <span class="cert-name">企业数据合规官 (CDPO)</span>
                                        <span class="cert-org">中国信息通信研究院</span>
                                    </div>
                                </div>
                                <div class="cert-item">
                                    <span class="cert-emoji">🔏</span>
                                    <div class="cert-info">
                                        <span class="cert-name">法律职业资格（律师）</span>
                                        <span class="cert-org">中华人民共和国司法部</span>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </section>

            <!-- ===== 模块2：合规培训记录 ===== -->
            <section class="module-card">
                <div class="module-header">
                    <div class="module-icon blue">📋</div>
                    <h3>合规培训记录</h3>
                </div>
                <div class="module-body">
                    <div class="training-record">
                        <div class="record-item">
                            <span class="record-label">📅 培训日期</span>
                            <span class="record-value"><strong>2026 年 7 月 2 日</strong></span>
                        </div>
                        <div class="record-item">
                            <span class="record-label">🏢 培训单位</span>
                            <span class="record-value"><strong>山东亦度生物技术有限公司</strong></span>
                        </div>
                        <div class="record-item">
                            <span class="record-label">📘 培训主题</span>
                            <span class="record-value">企业合规管理专题培训 <span class="record-tag">必修</span></span>
                        </div>
                        <div class="record-item">
                            <span class="record-label">👨‍🏫 培训讲师</span>
                            <span class="record-value">合规管理专家 李建华 教授</span>
                        </div>
                        <div class="record-item">
                            <span class="record-label">⏱️ 培训时长</span>
                            <span class="record-value">4 小时（09:00 – 13:00）</span>
                        </div>
                        <div class="record-item">
                            <span class="record-label">📍 培训地点</span>
                            <span class="record-value">山东亦度总部 · 培训中心 3F 报告厅</span>
                        </div>
                        <div class="record-item" style="border-left-color:#f39c12; background:#fefaf0;">
                            <span class="record-label">👥 参训人数</span>
                            <span class="record-value"><strong>45 人</strong> <span style="color:#7a8fa5;font-size:13px;">（签到率 100%）</span></span>
                        </div>
                    </div>
                </div>
            </section>

            <!-- ===== 模块3：合规学习登录入口 ===== -->
            <section class="module-card">
                <div class="module-header">
                    <div class="module-icon green">📖</div>
                    <h3>合规学习登录入口</h3>
                </div>
                <div class="module-body">
                    <form class="login-form" id="studyLoginForm" onsubmit="return false;">
                        <div class="form-group">
                            <label><span class="label-icon">👤</span> 账号</label>
                            <input type="text" id="studyUser" placeholder="请输入学习账号" value="study_001" />
                        </div>
                        <div class="form-group">
                            <label><span class="label-icon">🔒</span> 密码</label>
                            <input type="password" id="studyPass" placeholder="请输入学习密码" value="123456" />
                        </div>
                        <button type="button" class="btn-login" onclick="handleStudyLogin()">
                            <span class="btn-icon">🚀</span> 进入学习平台
                        </button>
                        <div class="login-hint">
                            💡 默认账号 <span>study_001</span> ｜ 密码 <span>123456</span>
                        </div>
                    </form>
                </div>
            </section>

            <!-- ===== 模块4：合规考试登录入口 ===== -->
            <section class="module-card">
                <div class="module-header">
                    <div class="module-icon orange">📝</div>
                    <h3>合规考试登录入口</h3>
                </div>
                <div class="module-body">
                    <form class="login-form" id="examLoginForm" onsubmit="return false;">
                        <div class="form-group">
                            <label><span class="label-icon">👤</span> 账号</label>
                            <input type="text" id="examUser" placeholder="请输入考试账号" value="exam_2026" />
                        </div>
                        <div class="form-group">
                            <label><span class="label-icon">🔒</span> 密码</label>
                            <input type="password" id="examPass" placeholder="请输入考试密码" value="secure2026" />
                        </div>
                        <button type="button" class="btn-login" onclick="handleExamLogin()">
                            <span class="btn-icon">📊</span> 进入考试系统
                        </button>
                        <div class="login-hint">
                            💡 默认账号 <span>exam_2026</span> ｜ 密码 <span>secure2026</span>
                        </div>
                    </form>
                </div>
            </section>

            <!-- ===== 模块5：合规培训班毕业展示 ===== -->
            <section class="module-card">
                <div class="module-header">
                    <div class="module-icon purple">🎓</div>
                    <h3>合规培训班毕业展示</h3>
                </div>
                <div class="module-body">
                    <div class="graduate-grid" id="graduateGrid">
                        <!-- 由 JavaScript 动态渲染 -->
                    </div>
                    <div class="graduate-footer">
                        <span class="total">🎯 本期毕业 <span id="graduateCount">0</span> 人</span>
                        <span>📅 毕业日期：2026 年 6 月 30 日</span>
                    </div>
                </div>
            </section>

        </div>

        <!-- ===== 页脚 ===== -->
        <footer class="footer">
            © 2026 <a href="#">山东亦度生物技术有限公司</a> · 合规专业化考核平台 v2.4 ·
            鲁ICP备 2026000000 号
        </footer>

    </div>

    <script>
        // ============================================================
        //  1. 毕业学员数据
        // ============================================================
        const graduates = [
            { name: '王梓睿', cert: 'YD-HG-2026-001', emoji: '👨‍💼' },
            { name: '李沐瑶', cert: 'YD-HG-2026-002', emoji: '👩‍💼' },
            { name: '张一辰', cert: 'YD-HG-2026-003', emoji: '👨‍💻' },
            { name: '刘雨桐', cert: 'YD-HG-2026-004', emoji: '👩‍💻' },
            { name: '陈子轩', cert: 'YD-HG-2026-005', emoji: '👨‍🔬' },
            { name: '赵若曦', cert: 'YD-HG-2026-006', emoji: '👩‍🔬' },
            { name: '孙宇航', cert: 'YD-HG-2026-007', emoji: '👨‍⚖️' },
            { name: '周子涵', cert: 'YD-HG-2026-008', emoji: '👩‍⚖️' },
        ];

        // ============================================================
        //  2. 渲染毕业展示
        // ============================================================
        function renderGraduates() {
            const grid = document.getElementById('graduateGrid');
            if (!grid) return;

            grid.innerHTML = graduates.map(g => `
                        <div class="graduate-card">
                            <div class="graduate-avatar">${g.emoji}</div>
                            <div class="graduate-name">${g.name}</div>
                            <div class="graduate-cert">${g.cert}</div>
                            <div class="graduate-badge">✅ 已毕业</div>
                        </div>
                    `).join('');

            document.getElementById('graduateCount').textContent = graduates.length;
        }

        // ============================================================
        //  3. Toast 提示
        // ============================================================
        let toastTimer = null;

        function showToast(message, icon = '✅') {
            const toast = document.getElementById('toast');
            const msgEl = document.getElementById('toastMessage');
            if (!toast || !msgEl) return;

            if (toastTimer) {
                clearTimeout(toastTimer);
                toastTimer = null;
            }

            msgEl.textContent = message;
            toast.querySelector('.toast-icon').textContent = icon;
            toast.classList.add('show');

            toastTimer = setTimeout(() => {
                toast.classList.remove('show');
                toastTimer = null;
            }, 3000);
        }

        // ============================================================
        //  4. 登录处理
        // ============================================================
        function handleStudyLogin() {
            const user = document.getElementById('studyUser').value.trim();
            const pass = document.getElementById('studyPass').value.trim();

            if (!user || !pass) {
                showToast('请完整填写账号和密码！', '⚠️');
                return;
            }

            showToast(`🎉 欢迎回来，${user}！学习平台登录成功`, '📖');
        }

        function handleExamLogin() {
            const user = document.getElementById('examUser').value.trim();
            const pass = document.getElementById('examPass').value.trim();

            if (!user || !pass) {
                showToast('请完整填写账号和密码！', '⚠️');
                return;
            }

            showToast(`🎉 欢迎，${user}！考试系统登录成功`, '📝');
        }

        // ============================================================
        //  5. 键盘支持 & 初始化
        // ============================================================
        document.addEventListener('DOMContentLoaded', function() {
            const studyForm = document.getElementById('studyLoginForm');
            studyForm.addEventListener('keydown', function(e) {
                if (e.key === 'Enter') {
                    e.preventDefault();
                    handleStudyLogin();
                }
            });

            const examForm = document.getElementById('examLoginForm');
            examForm.addEventListener('keydown', function(e) {
                if (e.key === 'Enter') {
                    e.preventDefault();
                    handleExamLogin();
                }
            });

            renderGraduates();

            setTimeout(() => {
                const firstInput = document.querySelector('.form-group input');
                if (firstInput) firstInput.focus();
            }, 300);
        });

        console.log('🏛️ 山东亦度合规专业化考核平台 已加载 (首席合规官已置顶)');
        console.log(`🎓 共 ${graduates.length} 位毕业学员`);
    </script>

</body>
</html>