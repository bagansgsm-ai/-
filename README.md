<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>深切缅怀伟大领袖毛主席</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@400;500;600;700&family=Noto+Sans+SC:wght@300;400;500;700&display=swap" rel="stylesheet">
    <style>
        /* 基础样式与重置 */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: "Noto Serif SC", "Noto Sans SC", "Microsoft YaHei", serif;
        }
        
        :root {
            --primary-red: #8B1A1A;
            --primary-gold: #D4AF37;
            --warm-white: #F8F4E9;
            --dark-black: #2A2A2A;
            --light-gray: #f5f5f5;
            --medium-gray: #e0e0e0;
            --light-shadow: rgba(0, 0, 0, 0.08);
        }
        
        html {
            scroll-behavior: smooth;
        }
        
        body {
            background-color: white;
            color: var(--dark-black);
            line-height: 1.6;
            overflow-x: hidden;
            display: flex;
            flex-direction: column;
            min-height: 100vh;
        }
        
        /* 页面容器样式 - 修复显示问题 */
        .page-container {
            display: none;
            flex: 1;
            width: 100%;
            padding-top: 80px;
            overflow-y: auto;
            min-height: calc(100vh - 80px);
            opacity: 0;
            transition: opacity 0.4s ease;
        }
        
        .page-container.active {
            display: block;
            opacity: 1;
        }
        
        /* 导航栏样式 - 优化为白色背景 */
        .navbar {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            background: white;
            box-shadow: 0 2px 10px var(--light-shadow);
            z-index: 1000;
            transition: all 0.3s ease;
        }
        
        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            height: 80px;
        }
        
        .logo {
            display: flex;
            align-items: center;
            color: var(--primary-red);
            font-weight: 700;
            font-size: 1.4rem;
            text-decoration: none;
            transition: transform 0.3s ease;
        }
        
        .logo:hover {
            transform: scale(1.05);
        }
        
        .logo i {
            margin-right: 10px;
            color: var(--primary-red);
        }
        
        .nav-menu {
            display: flex;
            list-style: none;
        }
        
        .nav-item {
            margin-left: 30px;
            position: relative;
        }
        
        .nav-link {
            color: var(--dark-black);
            text-decoration: none;
            font-size: 1rem;
            font-weight: 500;
            transition: all 0.3s ease;
            position: relative;
            padding: 8px 15px;
            border-radius: 4px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        
        .nav-link:hover {
            color: var(--primary-red);
        }
        
        .nav-link.active {
            color: var(--primary-red);
            font-weight: 600;
        }
        
        .nav-link::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 0;
            height: 2px;
            background-color: var(--primary-red);
            transition: width 0.3s ease;
        }
        
        .nav-link:hover::after,
        .nav-link.active::after {
            width: 80%;
        }
        
        .dropdown-menu {
            position: absolute;
            top: 100%;
            left: -20px;
            background-color: white;
            min-width: 200px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            border-radius: 5px;
            opacity: 0;
            visibility: hidden;
            transform: translateY(10px);
            transition: all 0.3s ease;
            z-index: 1002;
        }
        
        .dropdown-menu a {
            display: block;
            padding: 12px 20px;
            color: var(--dark-black);
            text-decoration: none;
            transition: all 0.3s ease;
            border-bottom: 1px solid #f0f0f0;
        }
        
        .dropdown-menu a:hover {
            background-color: #f9f9f9;
            color: var(--primary-red);
        }
        
        .dropdown-menu a:last-child {
            border-bottom: none;
        }
        
        .nav-item:hover .dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }
        
        /* 汉堡菜单样式 - 使用CSS绘制三条细线 */
        .hamburger {
            display: none;
            cursor: pointer;
            width: 24px;
            height: 18px;
            position: relative;
            flex-direction: column;
            justify-content: space-between;
        }
        
        .hamburger-line {
            width: 100%;
            height: 2px;
            background-color: var(--dark-black);
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            transform-origin: center;
        }
        
        .hamburger.active .hamburger-line:nth-child(1) {
            transform: rotate(45deg) translate(6px, 6px);
        }
        
        .hamburger.active .hamburger-line:nth-child(2) {
            opacity: 0;
        }
        
        .hamburger.active .hamburger-line:nth-child(3) {
            transform: rotate(-45deg) translate(6px, -6px);
        }
        
        /* 英雄区域样式 - 使用1.jpg作为背景 */
        .hero {
            height: 100vh;
            background: linear-gradient(rgba(0, 0, 0, 0.6), rgba(0, 0, 0, 0.4)), 
                        url('1.jpg');
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
            padding: 0 20px;
            position: relative;
        }
        
        .hero-content {
            max-width: 800px;
            z-index: 1;
        }
        
        .hero-title {
            font-size: 3.5rem;
            margin-bottom: 20px;
            text-shadow: 2px 2px 5px rgba(0, 0, 0, 0.5);
            animation: fadeInUp 1s ease;
        }
        
        .hero-subtitle {
            font-size: 1.5rem;
            margin-bottom: 30px;
            color: var(--primary-gold);
            animation: fadeInUp 1s ease 0.3s both;
        }
        
        .hero-quote {
            font-size: 1.2rem;
            font-style: italic;
            margin-bottom: 40px;
            animation: fadeInUp 1s ease 0.6s both;
        }
        
        .hero-btns {
            display: flex;
            justify-content: center;
            gap: 20px;
        }
        
        .hero-btn {
            background: white;
            color: var(--primary-red);
            border: none;
            padding: 12px 30px;
            font-size: 1.1rem;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            display: inline-flex;
            align-items: center;
            text-decoration: none;
            font-weight: 500;
        }
        
        .hero-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
            background: var(--primary-red);
            color: white;
        }
        
        .hero-btn:active {
            transform: translateY(1px);
        }
        
        .hero-btn i {
            margin-right: 10px;
        }
        
        .scroll-indicator {
            position: absolute;
            bottom: 30px;
            left: 50%;
            transform: translateX(-50%);
            color: white;
            font-size: 2rem;
            animation: bounce 2s infinite;
        }
        
        /* 内容区域通用样式 */
        .section {
            padding: 100px 20px;
            max-width: 1200px;
            margin: 0 auto;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 60px;
            color: var(--primary-red);
            position: relative;
            font-size: 2.2rem;
        }
        
        .section-title::after {
            content: '';
            position: absolute;
            bottom: -15px;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 3px;
            background-color: var(--primary-gold);
        }
        
        /* 献花功能样式 */
        .flower-section {
            background-color: white;
            border-radius: 10px;
            box-shadow: 0 5px 20px var(--light-shadow);
            padding: 40px;
            text-align: center;
        }
        
        .flower-btn {
            background: var(--primary-red);
            color: white;
            border: none;
            padding: 15px 40px;
            font-size: 1.2rem;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 5px 15px rgba(139, 26, 26, 0.3);
            display: inline-flex;
            align-items: center;
            margin-bottom: 30px;
        }
        
        .flower-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(139, 26, 26, 0.4);
        }
        
        .flower-btn:active {
            transform: translateY(1px);
        }
        
        .flower-btn i {
            margin-right: 10px;
        }
        
        .flower-message {
            margin-top: 20px;
            padding: 15px;
            background-color: var(--light-gray);
            border-radius: 8px;
            border-left: 4px solid var(--primary-gold);
            display: none;
            transition: all 0.3s ease;
        }
        
        .flower-message.warning {
            border-left-color: #ff9800;
            background-color: #fff3e0;
        }
        
        /* 献花效果样式 */
        .flower-effect {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 9999;
        }
        
        .flower {
            position: absolute;
            font-size: 2rem;
            color: var(--primary-red);
            opacity: 0;
            animation: flowerFall 5s linear forwards;
        }
        
        .flower-count {
            font-size: 1.5rem;
            font-weight: bold;
            color: var(--primary-red);
            margin-top: 15px;
            transition: all 0.3s ease;
        }
        
        /* 时间线样式 - 修复内容高度问题 */
        .timeline-container {
            position: relative;
            max-width: 1000px;
            margin: 0 auto;
            overflow-x: auto;
            padding: 20px 0;
        }
        
        .timeline {
            display: flex;
            min-width: 900px;
            position: relative;
            padding-bottom: 40px;
        }
        
        .timeline::before {
            content: '';
            position: absolute;
            top: 50px;
            left: 0;
            right: 0;
            height: 3px;
            background: var(--primary-red);
            z-index: 1;
        }
        
        .timeline-item {
            flex: 1;
            padding: 0 15px;
            position: relative;
            text-align: center;
        }
        
        .timeline-marker {
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background: var(--primary-red);
            margin: 0 auto 20px;
            position: relative;
            z-index: 2;
            border: 3px solid white;
            box-shadow: 0 0 0 3px var(--primary-red);
        }
        
        .timeline-content {
            background: white;
            padding: 25px;
            border-radius: 8px;
            box-shadow: 0 3px 15px var(--light-shadow);
            transition: all 0.3s ease;
            height: auto;
            min-height: 300px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
        }
        
        .timeline-content:hover {
            transform: translateY(-5px);
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.15);
        }
        
        .timeline-date {
            font-weight: bold;
            color: var(--primary-red);
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .timeline-date i {
            margin-right: 8px;
            color: var(--primary-gold);
        }
        
        .timeline-title {
            font-size: 1.3rem;
            margin-bottom: 15px;
            color: var(--dark-black);
        }
        
        .timeline-desc {
            color: #555;
            line-height: 1.7;
            flex-grow: 1;
            overflow-y: auto;
        }
        
        /* 文献资料样式 - 改为垂直滚动 */
        .documents-container {
            max-height: 600px;
            overflow-y: auto;
            padding-right: 10px;
        }
        
        .documents-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 30px;
        }
        
        .document-card {
            background: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 5px 15px var(--light-shadow);
            transition: all 0.3s ease;
            display: flex;
            flex-direction: column;
        }
        
        .document-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
        }
        
        /* 修复：图片完全显示，不被遮挡 */
        .document-img {
            width: 100%;
            height: 200px;
            object-fit: contain;
            object-position: center;
            background-color: #f9f9f9;
            padding: 5px;
        }
        
        .document-content {
            padding: 25px;
            flex-grow: 1;
            display: flex;
            flex-direction: column;
        }
        
        .document-title {
            font-size: 1.3rem;
            margin-bottom: 10px;
            color: var(--primary-red);
        }
        
        .document-excerpt {
            color: #666;
            margin-bottom: 15px;
            flex-grow: 1;
        }
        
        .document-link {
            display: inline-flex;
            align-items: center;
            color: var(--primary-gold);
            text-decoration: none;
            font-weight: bold;
            transition: all 0.3s ease;
            margin-top: auto;
        }
        
        .document-link:hover {
            color: var(--primary-red);
        }
        
        .document-link i {
            margin-left: 5px;
            transition: transform 0.3s ease;
        }
        
        .document-link:hover i {
            transform: translateX(5px);
        }
        
        /* 诗词展示样式 - 固定高度 */
        .poetry-section {
            background: white;
            border-radius: 10px;
            padding: 40px;
            box-shadow: 0 5px 20px var(--light-shadow);
        }
        
        .poetry-container {
            max-width: 800px;
            margin: 0 auto;
        }
        
        .poetry-card {
            background: white;
            padding: 40px;
            border-radius: 8px;
            box-shadow: 0 5px 20px var(--light-shadow);
            text-align: center;
            position: relative;
            min-height: 400px;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }
        
        .poetry-card::before {
            content: """;
            position: absolute;
            top: -20px;
            left: 20px;
            font-size: 80px;
            color: var(--primary-gold);
            opacity: 0.2;
            font-family: Georgia, serif;
        }
        
        .poetry-title {
            font-size: 1.5rem;
            color: var(--primary-red);
            margin-bottom: 20px;
        }
        
        .poetry-content {
            font-size: 1.1rem;
            line-height: 1.8;
            margin-bottom: 20px;
            font-style: italic;
            overflow-y: auto;
            max-height: 250px;
        }
        
        .poetry-nav {
            display: flex;
            justify-content: center;
            margin-top: 30px;
        }
        
        .poetry-btn {
            background: none;
            border: 2px solid var(--primary-gold);
            color: var(--primary-gold);
            padding: 8px 20px;
            margin: 0 10px;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
        }
        
        .poetry-btn:hover {
            background-color: var(--primary-gold);
            color: white;
        }
        
        /* 历史影像样式 - 改为自动滚动，统一黄金比例 */
        .gallery-container {
            overflow: hidden;
            position: relative;
            padding: 20px 0;
            height: 350px;
        }
        
        .gallery-track {
            display: flex;
            position: absolute;
            left: 0;
            top: 0;
            height: 100%;
            animation: scrollGallery 40s linear infinite;
        }
        
        .gallery-item {
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 5px 15px var(--light-shadow);
            transition: all 0.3s ease;
            position: relative;
            width: 300px; /* 固定宽度 */
            height: 185px; /* 黄金比例高度 (300 / 1.618) */
            margin-right: 25px;
            flex-shrink: 0;
            cursor: pointer;
        }
        
        .gallery-item:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
            animation-play-state: paused;
        }
        
        .gallery-img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }
        
        .gallery-item:hover .gallery-img {
            transform: scale(1.05);
        }
        
        /* 修复：图集描述点击显示 - 新增样式 */
        .gallery-caption {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(transparent, rgba(0, 0, 0, 0.8));
            color: white;
            padding: 15px;
            transform: translateY(100%);
            transition: transform 0.3s ease;
            max-height: 100%;
            overflow-y: auto;
            display: block;
        }
        
        .gallery-item.active .gallery-caption {
            transform: translateY(0);
        }
        
        /* 视频区域样式 */
        .videos-container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .video-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 30px;
        }

        .video-item {
            background: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px var(--light-shadow);
            transition: all 0.3s ease;
        }

        .video-item:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
        }

        .video-wrapper {
            position: relative;
            width: 100%;
            height: 200px;
            overflow: hidden;
        }

        .video-thumbnail {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }

        .video-item:hover .video-thumbnail {
            transform: scale(1.05);
        }

        .video-play-btn {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 60px;
            height: 60px;
            background: rgba(139, 26, 26, 0.8);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.5rem;
            transition: all 0.3s ease;
            cursor: pointer;
        }

        .video-play-btn:hover {
            background: rgba(139, 26, 26, 1);
            transform: translate(-50%, -50%) scale(1.1);
        }

        .video-title {
            padding: 20px;
            font-size: 1.2rem;
            color: var(--primary-red);
            text-align: center;
            margin: 0;
        }
        
        /* 留言功能样式 */
        .message-section {
            background-color: white;
            border-radius: 10px;
            padding: 40px;
            box-shadow: 0 5px 20px var(--light-shadow);
        }
        
        .message-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 40px;
        }
        
        .message-form-container {
            padding-right: 20px;
            border-right: 1px solid var(--medium-gray);
        }
        
        .message-form {
            display: grid;
            gap: 20px;
        }
        
        .form-group {
            display: flex;
            flex-direction: column;
        }
        
        .form-label {
            margin-bottom: 8px;
            color: var(--primary-red);
            font-weight: bold;
            display: flex;
            align-items: center;
        }
        
        .notice-icon {
            margin-left: 10px;
            color: var(--primary-gold);
            cursor: pointer;
            transition: all 0.3s ease;
        }
        
        .notice-icon:hover {
            color: var(--primary-red);
            transform: scale(1.1);
        }
        
        .notice-tooltip {
            position: absolute;
            background: rgba(0, 0, 0, 0.8);
            color: white;
            padding: 10px;
            border-radius: 5px;
            font-size: 0.9rem;
            max-width: 300px;
            z-index: 1000;
            display: none;
        }
        
        .form-input, .form-textarea {
            padding: 12px 15px;
            border: 1px solid var(--medium-gray);
            border-radius: 5px;
            font-size: 1rem;
            transition: all 0.3s ease;
        }
        
        .form-input:focus, .form-textarea:focus {
            outline: none;
            border-color: var(--primary-gold);
            box-shadow: 0 0 0 2px rgba(212, 175, 55, 0.2);
        }
        
        .form-textarea {
            min-height: 150px;
            resize: vertical;
        }
        
        .submit-btn {
            background: var(--primary-red);
            color: white;
            border: none;
            padding: 15px;
            font-size: 1.1rem;
            border-radius: 5px;
            cursor: pointer;
            transition: all 0.3s ease;
            margin-top: 10px;
            font-weight: 500;
        }
        
        .submit-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(139, 26, 26, 0.3);
        }
        
        .message-list-container {
            max-height: 500px;
            overflow-y: auto;
            padding-right: 10px;
        }
        
        .message-list {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }
        
        .message-item {
            background-color: var(--light-gray);
            padding: 20px;
            border-radius: 8px;
            border-left: 4px solid var(--primary-gold);
            transition: all 0.3s ease;
        }
        
        .message-item:hover {
            transform: translateX(5px);
            box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
        }
        
        .message-header {
            display: flex;
            justify-content: space-between;
            margin-bottom: 10px;
        }
        
        .message-author {
            font-weight: bold;
            color: var(--primary-red);
        }
        
        .message-date {
            color: #888;
            font-size: 0.9rem;
        }
        
        /* 音乐播放器样式 - 修改为简约圆形设计 */
        .music-player {
            position: fixed;
            bottom: 20px;
            left: 20px;
            background: white;
            border-radius: 50px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            padding: 10px;
            display: flex;
            align-items: center;
            z-index: 999;
            transition: all 0.3s ease;
            width: 60px;
            height: 60px;
            justify-content: center;
        }
        
        .music-player:hover {
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
            transform: scale(1.05);
        }
        
        .player-controls {
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .player-btn {
            background: var(--primary-red);
            border: none;
            color: white;
            font-size: 1.2rem;
            cursor: pointer;
            transition: all 0.3s ease;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .player-btn:hover {
            background-color: #6d0f0f;
            transform: scale(1.1);
        }
        
        .player-info, .player-progress {
            display: none;
        }
        
        /* 页脚样式 - 简化联系方式 */
        .footer {
            background-color: var(--primary-red);
            color: white;
            padding: 60px 20px 30px;
            margin-top: auto;
        }
        
        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 2fr 1fr 1fr 1fr;
            gap: 40px;
        }
        
        .footer-column h3 {
            color: var(--primary-gold);
            margin-bottom: 25px;
            font-size: 1.3rem;
            position: relative;
            padding-bottom: 10px;
        }
        
        .footer-column h3::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 40px;
            height: 2px;
            background-color: var(--primary-gold);
        }
        
        .footer-about p {
            margin-bottom: 20px;
            line-height: 1.7;
        }
        
        .footer-links {
            list-style: none;
        }
        
        .footer-links li {
            margin-bottom: 12px;
        }
        
        .footer-links a {
            color: rgba(255, 255, 255, 0.8);
            text-decoration: none;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
        }
        
        .footer-links a:hover {
            color: var(--primary-gold);
            transform: translateX(5px);
        }
        
        .footer-links a i {
            margin-right: 10px;
            width: 20px;
            text-align: center;
        }
        
        .footer-contact p {
            margin-bottom: 15px;
            display: flex;
            align-items: flex-start;
            color: rgba(255, 255, 255, 0.8);
        }
        
        .footer-contact i {
            margin-right: 10px;
            color: var(--primary-gold);
            margin-top: 3px;
        }
        
        .footer-social {
            display: flex;
            gap: 15px;
            margin-top: 20px;
        }
        
        .footer-social a {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background-color: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            color: white;
            transition: all 0.3s ease;
        }
        
        .footer-social a:hover {
            background-color: var(--primary-gold);
            transform: translateY(-3px);
        }
        
        .footer-bottom {
            margin-top: 50px;
            padding-top: 20px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            text-align: center;
            font-size: 0.9rem;
            color: rgba(255, 255, 255, 0.7);
        }
        
        .footer-bottom-links {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            margin-bottom: 15px;
        }
        
        .footer-bottom-links a {
            color: rgba(255, 255, 255, 0.7);
            margin: 0 15px;
            text-decoration: none;
            transition: color 0.3s ease;
        }
        
        .footer-bottom-links a:hover {
            color: var(--primary-gold);
        }
        
        /* 文档详情样式 */
        .document-detail {
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 30px;
        }
        
        .document-cover {
            width: 100%;
            border-radius: 8px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }
        
        .document-info h3 {
            color: var(--primary-red);
            margin-bottom: 15px;
        }
        
        .document-meta {
            display: flex;
            gap: 20px;
            margin-bottom: 15px;
            color: #666;
        }
        
        .document-meta span {
            display: flex;
            align-items: center;
        }
        
        .document-meta i {
            margin-right: 5px;
            color: var(--primary-gold);
        }
        
        .document-description {
            line-height: 1.7;
            margin-bottom: 20px;
        }
        
        .document-chapters {
            margin-top: 20px;
        }
        
        .document-chapters h4 {
            color: var(--primary-red);
            margin-bottom: 10px;
        }
        
        .document-chapters ul {
            padding-left: 20px;
        }
        
        .document-chapters li {
            margin-bottom: 8px;
            padding-left: 10px;
            position: relative;
        }
        
        .document-chapters li::before {
            content: "•";
            color: var(--primary-gold);
            position: absolute;
            left: -10px;
        }
        
        /* 资源页面样式 */
        .resource-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }
        
        .resource-card {
            background: white;
            border-radius: 8px;
            padding: 20px;
            box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
            transition: all 0.3s ease;
            border-left: 4px solid var(--primary-gold);
        }
        
        .resource-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.15);
        }
        
        .resource-card h4 {
            color: var(--primary-red);
            margin-bottom: 10px;
        }
        
        .resource-card p {
            color: #666;
            font-size: 0.9rem;
        }
        
        /* 返回按钮 */
        .back-btn {
            background: var(--primary-red);
            color: white;
            border: none;
            padding: 10px 20px;
            font-size: 1rem;
            border-radius: 5px;
            cursor: pointer;
            transition: all 0.3s ease;
            display: inline-flex;
            align-items: center;
            margin-bottom: 30px;
            text-decoration: none;
        }
        
        .back-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(139, 26, 26, 0.3);
        }
        
        .back-btn i {
            margin-right: 8px;
        }
        
        /* 新增：其他页面内容样式 */
        .other-page-content {
            max-width: 800px;
            margin: 0 auto;
            padding: 40px 20px;
        }
        
        .other-page-content h2 {
            color: var(--primary-red);
            margin-bottom: 30px;
            text-align: center;
        }
        
        .other-page-content p {
            margin-bottom: 20px;
            line-height: 1.7;
        }
        
        /* 弹窗样式 */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.5);
            z-index: 2000;
            justify-content: center;
            align-items: center;
            transition: opacity 0.3s ease;
        }
        
        .modal-content {
            background-color: white;
            padding: 30px;
            border-radius: 8px;
            max-width: 500px;
            width: 90%;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.2);
            position: relative;
            transform: scale(0.9);
            transition: transform 0.3s ease;
        }
        
        .modal.active .modal-content {
            transform: scale(1);
        }
        
        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            border-bottom: 1px solid var(--medium-gray);
            padding-bottom: 15px;
        }
        
        .modal-title {
            font-size: 1.3rem;
            color: var(--primary-red);
            font-weight: bold;
        }
        
        .close-btn {
            background: none;
            border: none;
            font-size: 1.5rem;
            color: #888;
            cursor: pointer;
            transition: color 0.3s ease;
        }
        
        .close-btn:hover {
            color: var(--primary-red);
        }
        
        .modal-body p {
            margin-bottom: 15px;
            line-height: 1.6;
        }
        
        .modal-footer {
            margin-top: 20px;
            text-align: right;
        }
        
        .modal-btn {
            background: var(--primary-red);
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
            cursor: pointer;
            transition: all 0.3s ease;
        }
        
        .modal-btn:hover {
            background-color: #6d0f0f;
        }
        
        /* 致敬烈士页面样式 */
        .tribute-section {
            background-color: white;
            padding: 60px 20px;
        }
        
        .tribute-container {
            max-width: 1000px;
            margin: 0 auto;
            text-align: center;
        }
        
        .tribute-monument {
            width: 100%;
            max-width: 500px;
            height: 300px;
            margin: 0 auto 40px;
            background: linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)), 
                        url('30.jpg');
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            border-radius: 10px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
        }
        
        .tribute-quote {
            font-size: 2rem;
            font-weight: bold;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
            max-width: 80%;
            line-height: 1.4;
        }
        
        .tribute-content {
            text-align: left;
            margin-top: 40px;
            line-height: 1.8;
        }
        
        .tribute-content p {
            margin-bottom: 20px;
        }
        
        /* 动画定义 */
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        
        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% {
                transform: translateY(0) translateX(-50%);
            }
            40% {
                transform: translateY(-10px) translateX(-50%);
            }
            60% {
                transform: translateY(-5px) translateX(-50%);
            }
        }
        
        @keyframes flowerFall {
            0% {
                opacity: 1;
                transform: translateY(-100px) rotate(0deg);
            }
            100% {
                opacity: 0;
                transform: translateY(100vh) rotate(360deg);
            }
        }
        
        @keyframes scrollGallery {
            0% {
                transform: translateX(0);
            }
            100% {
                transform: translateX(-50%);
            }
        }
        
        /* 响应式设计 */
        @media (max-width: 1024px) {
            .footer-content {
                grid-template-columns: 1fr 1fr;
                gap: 40px;
            }
        }
        
        @media (max-width: 768px) {
            .nav-menu {
                position: fixed;
                top: 80px;
                left: -100%;
                width: 100%;
                height: calc(100vh - 80px);
                background-color: white;
                flex-direction: column;
                align-items: center;
                justify-content: flex-start;
                padding-top: 50px;
                transition: left 0.5s ease;
                overflow-y: auto;
                box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            }
            
            .nav-menu.active {
                left: 0;
            }
            
            .nav-item {
                margin: 15px 0;
            }
            
            .dropdown-menu {
                position: static;
                opacity: 1;
                visibility: visible;
                transform: none;
                background: transparent;
                box-shadow: none;
                display: none;
            }
            
            .dropdown-menu a {
                color: var(--dark-black);
                border-bottom: 1px solid #f0f0f0;
            }
            
            .nav-item:hover .dropdown-menu {
                display: block;
            }
            
            .hamburger {
                display: flex;
            }
            
            .hero-title {
                font-size: 2.5rem;
            }
            
            .hero-subtitle {
                font-size: 1.2rem;
            }
            
            .section-title {
                font-size: 1.8rem;
            }
            
            .documents-grid {
                grid-template-columns: 1fr;
            }
            
            .hero-btns {
                flex-direction: column;
                align-items: center;
            }
            
            .message-container {
                grid-template-columns: 1fr;
            }
            
            .message-form-container {
                padding-right: 0;
                border-right: none;
                border-bottom: 1px solid var(--medium-gray);
                padding-bottom: 30px;
            }
            
            .footer-content {
                grid-template-columns: 1fr;
                gap: 40px;
            }
            
            .gallery-item {
                width: 250px;
                height: 155px;
            }
            
            .music-player {
                bottom: 10px;
                left: 10px;
                padding: 8px;
                width: 50px;
                height: 50px;
            }
            
            .player-btn {
                width: 35px;
                height: 35px;
                font-size: 1rem;
            }

            .video-grid {
                grid-template-columns: 1fr;
            }
            
            .tribute-quote {
                font-size: 1.5rem;
            }
        }
        
        @media (max-width: 480px) {
            .hero-title {
                font-size: 2rem;
            }
            
            .section {
                padding: 80px 15px;
            }
            
            .flower-section, .message-section, .poetry-section {
                padding: 25px;
            }
            
            .resource-grid {
                grid-template-columns: 1fr;
            }
            
            .gallery-item {
                width: 200px;
                height: 124px;
            }
            
            .tribute-quote {
                font-size: 1.2rem;
            }
        }
    </style>
</head>
<body>
    <!-- 音乐播放器 -->
    <div class="music-player" id="music-player">
        <div class="player-controls">
            <button class="player-btn" id="play-btn">
                <i class="fas fa-play"></i>
            </button>
        </div>
        <audio id="bg-music" loop>
            <source src="1.mp3" type="audio/mpeg">
            您的浏览器不支持音频元素。
        </audio>
    </div>

    <!-- 弹窗 -->
    <div class="modal" id="notice-modal">
        <div class="modal-content">
            <div class="modal-header">
                <h3 class="modal-title">留言合规提示</h3>
                <button class="close-btn" id="close-modal">&times;</button>
            </div>
            <div class="modal-body">
                <p>根据《中华人民共和国网络安全法》、《互联网信息服务管理办法》等相关法律法规，您的留言内容必须符合国家法律法规，不得包含以下内容：</p>
                <ul style="margin-left: 20px; margin-bottom: 15px;">
                    <li>反对宪法确定的基本原则的；</li>
                    <li>危害国家安全，泄露国家秘密，颠覆国家政权，破坏国家统一的；</li>
                    <li>损害国家荣誉和利益的；</li>
                    <li>煽动民族仇恨、民族歧视，破坏民族团结的；</li>
                    <li>破坏国家宗教政策，宣扬邪教和封建迷信的；</li>
                    <li>散布谣言，扰乱社会秩序，破坏社会稳定的；</li>
                    <li>散布淫秽、色情、赌博、暴力、凶杀、恐怖或者教唆犯罪的；</li>
                    <li>侮辱或者诽谤他人，侵害他人合法权益的；</li>
                    <li>含有法律、行政法规禁止的其他内容的。</li>
                </ul>
                <p>如有违反上述规定的留言内容，我们将依法进行处理，情节严重的将移交司法机关处理，可能面临行政处罚甚至刑事责任。</p>
            </div>
            <div class="modal-footer">
                <button class="modal-btn" id="confirm-notice">我已阅读并理解</button>
            </div>
        </div>
    </div>

    <!-- 导航栏 -->
    <nav class="navbar">
        <div class="nav-container">
            <a href="#home" class="logo" data-page="home">
                <i class="fas fa-landmark"></i>
                <span>深切缅怀毛主席</span>
            </a>
            <ul class="nav-menu">
                <li class="nav-item"><a href="#tribute" class="nav-link" data-page="tribute">致敬英烈</a></li>
                <li class="nav-item"><a href="#home" class="nav-link active" data-page="home">首页</a></li>
                <li class="nav-item"><a href="#timeline" class="nav-link" data-page="home" data-scroll="timeline">光辉岁月</a></li>
                <li class="nav-item"><a href="#documents" class="nav-link" data-page="home" data-scroll="documents">经典著作</a></li>
                <li class="nav-item"><a href="#poetry" class="nav-link" data-page="home" data-scroll="poetry">诗词作品</a></li>
                <li class="nav-item"><a href="#gallery" class="nav-link" data-page="home" data-scroll="gallery">历史图集</a></li>
                <li class="nav-item"><a href="#videos" class="nav-link" data-page="home" data-scroll="videos">珍贵影像</a></li>
                <li class="nav-item"><a href="#message" class="nav-link" data-page="home" data-scroll="message">留言缅怀</a></li>
                <li class="nav-item">
                    <a href="#more" class="nav-link">更多 <i class="fas fa-chevron-down"></i></a>
                    <div class="dropdown-menu">
                        <a href="#about" data-page="about">关于我们</a>
                        <a href="#contact" data-page="contact">联系我们</a>
                        <a href="#resources" data-page="resources">资源中心</a>
                        <a href="#studies" data-page="studies">学习园地</a>
                        <a href="#events" data-page="events">纪念活动</a>
                        <a href="#disclaimer" data-page="disclaimer">免责声明</a>
                    </div>
                </li>
            </ul>
            <div class="hamburger">
                <div class="hamburger-line"></div>
                <div class="hamburger-line"></div>
                <div class="hamburger-line"></div>
            </div>
        </div>
    </nav>

    <!-- 致敬烈士页面 -->
    <div id="tribute-page" class="page-container">
        <div class="tribute-section">
            <div class="tribute-container">
                <!-- 新增：返回主页按钮 -->
                <a href="#home" class="back-btn" data-page="home"><i class="fas fa-arrow-left"></i> 返回首页</a>
                <h2 class="section-title">致敬革命英烈</h2>
                <div class="tribute-monument">
                    <div class="tribute-quote">人民英雄永垂不朽</div>
                </div>
                <div class="tribute-content">
                    <p>在中国革命和建设的伟大历程中，无数革命先烈为了民族独立、人民解放和国家富强，英勇奋斗、不怕牺牲，用鲜血和生命谱写了气壮山河的英雄史诗。</p>
                    <p>从井冈山的星星之火到万里长征的艰难跋涉，从抗日战争的烽火硝烟到解放战争的英勇奋战，从抗美援朝的保家卫国到社会主义建设的不懈奋斗，无数革命先烈用坚定的理想信念和无私的奉献精神，铸就了中华民族的精神丰碑。</p>
                    <p>他们中有为革命事业献出宝贵生命的红军战士，有在抗日战争中英勇牺牲的民族英雄，有在解放战争中壮烈殉国的解放军将士，有在抗美援朝战争中保家卫国的志愿军战士，还有在和平建设时期为国家和人民利益献身的英雄模范。</p>
                    <p>他们的名字或许不为人知，但他们的功绩永载史册；他们的生命或许短暂，但他们的精神永放光芒。正是有了他们的英勇奋斗和无私奉献，才有了我们今天的幸福生活，才有了中华民族的伟大复兴。</p>
                    <p>我们深切缅怀所有为中国人民解放事业和社会主义建设事业英勇献身的革命先烈，他们的崇高精神和光辉业绩将永远激励我们不忘初心、牢记使命，为实现中华民族伟大复兴的中国梦而不懈奋斗！</p>
                    <p style="text-align: center; font-weight: bold; margin-top: 30px; color: var(--primary-red);">革命先烈永垂不朽！人民英雄永垂不朽！</p>
                </div>
            </div>
        </div>
    </div>

    <!-- 首页 -->
    <div id="home-page" class="page-container active">
        <!-- 英雄区域 -->
        <section class="hero" id="home">
            <div class="hero-content">
                <h1 class="hero-title">人民领袖 千秋楷模</h1>
                <p class="hero-subtitle">纪念伟大领袖毛泽东同志</p>
                <p class="hero-quote">"人民，只有人民，才是创造世界历史的动力。"</p>
                <div class="hero-btns">
                    <a href="#timeline" class="hero-btn" data-page="home" data-scroll="timeline">
                        <i class="fas fa-history"></i> 光辉岁月
                    </a>
                    <a href="#flower" class="hero-btn" data-page="home" data-scroll="flower">
                        <i class="fas fa-fan"></i> 敬献鲜花
                    </a>
                </div>
            </div>
            <div class="scroll-indicator">
                <i class="fas fa-chevron-down"></i>
            </div>
        </section>

        <!-- 献花功能 -->
        <section class="section" id="flower">
            <h2 class="section-title">敬献鲜花</h2>
            <div class="flower-section">
                <button class="flower-btn" id="flower-button">
                    <i class="fas fa-fan"></i> 点击献花
                </button>
                <div class="flower-count" id="flower-count">
                    您已献花 <span id="flower-personal-count">0</span> 次
                </div>
                <div class="flower-message" id="flower-message">
                    感谢您的缅怀之情！您的鲜花已敬献。
                </div>
                <p>点击上方按钮，向伟大领袖毛主席敬献一朵虚拟鲜花，表达您的缅怀之情。</p>
            </div>
        </section>

        <!-- 时间线 -->
        <section class="section" id="timeline">
            <h2 class="section-title">光辉岁月</h2>
            <div class="timeline-container">
                <div class="timeline">
                    <div class="timeline-item">
                        <div class="timeline-marker"></div>
                        <div class="timeline-content">
                            <div class="timeline-date"><i class="fas fa-calendar-alt"></i> 1893年12月26日</div>
                            <h3 class="timeline-title">诞生于湖南韶山</h3>
                            <p class="timeline-desc">毛泽东同志诞生于湖南省湘潭县韶山冲的一个农民家庭。他的父亲毛顺生是一位勤劳节俭的农民，母亲文七妹是一位善良慈祥的农村妇女。毛泽东从小聪明好学，8岁开始在家乡的私塾读书。少年时期的毛泽东就展现出对知识的渴求和对社会问题的关注，为他后来投身革命事业奠定了基础。</p>
                        </div>
                    </div>
                    <div class="timeline-item">
                        <div class="timeline-marker"></div>
                        <div class="timeline-content">
                            <div class="timeline-date"><i class="fas fa-calendar-alt"></i> 1921年7月</div>
                            <h3 class="timeline-title">参加中共一大</h3>
                            <p class="timeline-desc">毛泽东同志作为湖南代表参加中国共产党第一次全国代表大会，成为中国共产党的创始人之一。这次会议在上海法租界和浙江嘉兴南湖的一艘游船上举行，标志着中国共产党的正式成立。毛泽东同志在会上积极参与讨论，为党的早期建设和发展作出了重要贡献。</p>
                        </div>
                    </div>
                    <div class="timeline-item">
                        <div class="timeline-marker"></div>
                        <div class="timeline-content">
                            <div class="timeline-date"><i class="fas fa-calendar-alt"></i> 1927年9月</div>
                            <h3 class="timeline-title">领导秋收起义</h3>
                            <p class="timeline-desc">毛泽东同志在湘赣边界领导秋收起义，随后率领起义部队上井冈山，创建第一个农村革命根据地。这次起义是中国共产党独立领导武装斗争的开始，开辟了农村包围城市、武装夺取政权的革命道路。这一战略思想对中国革命的胜利具有决定性意义。</p>
                        </div>
                    </div>
                    <div class="timeline-item">
                        <div class="timeline-marker"></div>
                        <div class="timeline-content">
                            <div class="timeline-date"><i class="fas fa-calendar-alt"></i> 1935年1月</div>
                            <h3 class="timeline-title">遵义会议</h3>
                            <p class="timeline-desc">遵义会议确立了毛泽东同志在红军和党中央的领导地位，在极其危急的情况下挽救了党、挽救了红军、挽救了中国革命。这次会议是中国共产党历史上一个生死攸关的转折点，标志着中国共产党从幼年走向成熟。毛泽东同志的领导地位的确立，为中国革命指明了正确的方向。</p>
                        </div>
                    </div>
                    <div class="timeline-item">
                        <div class="timeline-marker"></div>
                        <div class="timeline-content">
                            <div class="timeline-date"><i class="fas fa-calendar-alt"></i> 1949年10月1日</div>
                            <h3 class="timeline-title">宣告新中国成立</h3>
                            <p class="timeline-desc">毛泽东同志在天安门城楼上庄严宣告中华人民共和国成立，中国人民从此站起来了。这一伟大事件标志着中国新民主主义革命的基本胜利，结束了中国半殖民地半封建社会的历史，开辟了中国历史的新纪元。毛泽东同志成为新中国的第一任国家主席。</p>
                        </div>
                    </div>
                    <div class="timeline-item">
                        <div class="timeline-marker"></div>
                        <div class="timeline-content">
                            <div class="timeline-date"><i class="fas fa-calendar-alt"></i> 2025年1月</div>
                            <h3 class="timeline-title">纪念网站建立</h3>
                            <p class="timeline-desc">深切缅怀伟大领袖毛主席纪念网站正式建立，旨在通过互联网技术传播毛主席的伟大思想和精神，让更多人了解这位伟大领袖的历史贡献，传承红色基因，弘扬革命精神。网站通过多种形式展示毛主席的生平事迹和思想理论，成为新时代缅怀伟人的重要平台。</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 文献资料 -->
        <section class="section" id="documents">
            <h2 class="section-title">经典著作</h2>
            <div class="documents-container">
                <div class="documents-grid">
                    <div class="document-card">
                        <img src="2.jpg" alt="实践论" class="document-img">
                        <div class="document-content">
                            <h3 class="document-title">《实践论》</h3>
                            <p class="document-excerpt">《实践论》是毛泽东同志关于马克思主义认识论的代表著作，写于1937年7月。它用马克思主义的认识论观点揭露党内的教条主义和经验主义，特别是教条主义的主观主义错误。</p>
                            <a href="#document1" class="document-link" data-page="document1">查看详情 <i class="fas fa-arrow-right"></i></a>
                        </div>
                    </div>
                    <div class="document-card">
                        <img src="3.jpg" alt="矛盾论" class="document-img">
                        <div class="document-content">
                            <h3 class="document-title">《矛盾论》</h3>
                            <p class="document-excerpt">《矛盾论》是毛泽东哲学思想的代表性著作，写于1937年8月。它是毛泽东继《实践论》之后，为了克服存在于中国共产党内的严重的教条主义思想而写的。</p>
                            <a href="#document2" class="document-link" data-page="document2">查看详情 <i class="fas fa-arrow-right"></i></a>
                        </div>
                    </div>
                    <div class="document-card">
                        <img src="4.jpg" alt="在延安文艺座谈会上的讲话" class="document-img">
                        <div class="document-content">
                            <h3 class="document-title">《在延安文艺座谈会上的讲话》</h3>
                            <p class="document-excerpt">1942年5月，毛泽东同志在延安文艺座谈会上发表重要讲话，提出了文艺为工农兵服务的方针，强调文艺工作者必须深入群众、深入实际斗争。</p>
                            <a href="#document3" class="document-link" data-page="document3">查看详情 <i class="fas fa-arrow-right"></i></a>
                        </div>
                    </div>
                    <div class="document-card">
                        <img src="5.jpg" alt="论持久战" class="document-img">
                        <div class="document-content">
                            <h3 class="document-title">《论持久战》</h3>
                            <p class="document-excerpt">《论持久战》是毛泽东同志于1938年5月26日至6月3日在延安抗日战争研究会上的讲演，系统地阐述了中国实行持久战以获得对日作战胜利的战略。</p>
                            <a href="#document4" class="document-link" data-page="document4">查看详情 <i class="fas fa-arrow-right"></i></a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 诗词展示 -->
        <section class="section" id="poetry">
            <h2 class="section-title">诗词作品</h2>
            <div class="poetry-section">
                <div class="poetry-container">
                    <div class="poetry-card">
                        <h3 class="poetry-title" id="poem-title">沁园春·雪</h3>
                        <div class="poetry-content" id="poem-content">
                            北国风光，千里冰封，万里雪飘。<br>
                            望长城内外，惟余莽莽；大河上下，顿失滔滔。<br>
                            山舞银蛇，原驰蜡象，欲与天公试比高。<br>
                            须晴日，看红装素裹，分外妖娆。<br><br>
                            江山如此多娇，引无数英雄竞折腰。<br>
                            惜秦皇汉武，略输文采；唐宗宋祖，稍逊风骚。<br>
                            一代天骄，成吉思汗，只识弯弓射大雕。<br>
                            俱往矣，数风流人物，还看今朝。
                        </div>
                    </div>
                    <div class="poetry-nav">
                        <button class="poetry-btn" id="prev-poem">上一首</button>
                        <span id="poem-counter">1/30</span>
                        <button class="poetry-btn" id="next-poem">下一首</button>
                    </div>
                </div>
            </div>
        </section>

        <!-- 历史图集 -->
        <section class="section" id="gallery">
            <h2 class="section-title">历史图集</h2>
            <div class="gallery-container">
                <div class="gallery-track" id="gallery-track">
                    <div class="gallery-item">
                        <img src="6.jpg" alt="开国大典" class="gallery-img">
                        <div class="gallery-caption">
                            <h3>开国大典</h3>
                            <p>1949年10月1日，毛泽东主席在天安门城楼上庄严宣告中华人民共和国成立，标志着中国人民从此站起来了，开启了中国历史的新纪元。</p>
                        </div>
                    </div>
                    <div class="gallery-item">
                        <img src="7.jpg" alt="著作创作" class="gallery-img">
                        <div class="gallery-caption">
                            <h3>革命理论创作</h3>
                            <p>延安时期，毛泽东同志在艰苦条件下坚持理论创作，撰写了多部重要著作，为中国革命指明了方向。</p>
                        </div>
                    </div>
                    <div class="gallery-item">
                        <img src="8.jpg" alt="革命根据地" class="gallery-img">
                        <div class="gallery-caption">
                            <h3>革命根据地</h3>
                            <p>井冈山等革命根据地是中国共产党领导人民进行武装斗争的重要基地，为中国革命的胜利奠定了坚实基础。</p>
                        </div>
                    </div>
                    <div class="gallery-item">
                        <img src="9.jpg" alt="伟人风采" class="gallery-img">
                        <div class="gallery-caption">
                            <h3>伟人风采</h3>
                            <p>毛泽东同志与人民群众在一起的珍贵瞬间，展现了人民领袖与人民群众的深厚感情。</p>
                        </div>
                    </div>
                    <div class="gallery-item">
                        <img src="10.jpg" alt="革命岁月" class="gallery-img">
                        <div class="gallery-caption">
                            <h3>革命岁月</h3>
                            <p>红军战士在革命战争时期的英勇奋战场景，展现了中国人民解放军的光荣传统和革命精神。</p>
                        </div>
                    </div>
                    <!-- 复制一份以实现无缝滚动 -->
                    <div class="gallery-item">
                        <img src="6.jpg" alt="开国大典" class="gallery-img">
                        <div class="gallery-caption">
                            <h3>开国大典</h3>
                            <p>1949年10月1日，毛泽东主席在天安门城楼上庄严宣告中华人民共和国成立，标志着中国人民从此站起来了，开启了中国历史的新纪元。</p>
                        </div>
                    </div>
                    <div class="gallery-item">
                        <img src="7.jpg" alt="著作创作" class="gallery-img">
                        <div class="gallery-caption">
                            <h3>革命理论创作</h3>
                            <p>延安时期，毛泽东同志在艰苦条件下坚持理论创作，撰写了多部重要著作，为中国革命指明了方向。</p>
                        </div>
                    </div>
                    <div class="gallery-item">
                        <img src="8.jpg" alt="革命根据地" class="gallery-img">
                        <div class="gallery-caption">
                            <h3>革命根据地</h3>
                            <p>井冈山等革命根据地是中国共产党领导人民进行武装斗争的重要基地，为中国革命的胜利奠定了坚实基础。</p>
                        </div>
                    </div>
                    <div class="gallery-item">
                        <img src="9.jpg" alt="伟人风采" class="gallery-img">
                        <div class="gallery-caption">
                            <h3>伟人风采</h3>
                            <p>毛泽东同志与人民群众在一起的珍贵瞬间，展现了人民领袖与人民群众的深厚感情。</p>
                        </div>
                    </div>
                    <div class="gallery-item">
                        <img src="10.jpg" alt="革命岁月" class="gallery-img">
                        <div class="gallery-caption">
                            <h3>革命岁月</h3>
                            <p>红军战士在革命战争时期的英勇奋战场景，展现了中国人民解放军的光荣传统和革命精神。</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 视频区域 -->
        <section class="section" id="videos">
            <h2 class="section-title">珍贵影像</h2>
            <div class="videos-container">
                <div class="video-grid">
                    <div class="video-item">
                        <div class="video-wrapper">
                            <img src="6.jpg" alt="开国大典彩色影像" class="video-thumbnail">
                            <div class="video-play-btn" data-video="1.mp4">
                                <i class="fas fa-play"></i>
                            </div>
                        </div>
                        <h3 class="video-title">开国大典彩色影像</h3>
                    </div>
                    <div class="video-item">
                        <div class="video-wrapper">
                            <img src="7.jpg" alt="第一届全国人民代表大会" class="video-thumbnail">
                            <div class="video-play-btn" data-video="2.mp4">
                                <i class="fas fa-play"></i>
                            </div>
                        </div>
                        <h3 class="video-title">第一届全国人民代表大会</h3>
                    </div>
                    <div class="video-item">
                        <div class="video-wrapper">
                            <img src="8.jpg" alt="第一届政治协商会议" class="video-thumbnail">
                            <div class="video-play-btn" data-video="3.mp4">
                                <i class="fas fa-play"></i>
                            </div>
                        </div>
                        <h3 class="video-title">第一届政治协商会议</h3>
                    </div>
                    <div class="video-item">
                        <div class="video-wrapper">
                            <img src="9.jpg" alt="怀念伟大领袖毛主席" class="video-thumbnail">
                            <div class="video-play-btn" data-video="4.mp4">
                                <i class="fas fa-play"></i>
                            </div>
                        </div>
                        <h3 class="video-title">怀念伟大领袖毛主席</h3>
                    </div>
                </div>
            </div>
        </section>

        <!-- 留言功能 -->
        <section class="section" id="message">
            <h2 class="section-title">留言缅怀</h2>
            <div class="message-section">
                <div class="message-success" id="message-success" style="display: none; background-color: #e8f5e9; color: #2e7d32; padding: 15px; border-radius: 5px; margin-bottom: 20px; border-left: 4px solid #4caf50;">
                    留言提交成功！感谢您的参与。
                </div>
                <div class="message-container">
                    <div class="message-form-container">
                        <form class="message-form" id="message-form">
                            <div class="form-group">
                                <label for="name" class="form-label">
                                    您的姓名 
                                    <i class="fas fa-exclamation-circle notice-icon" id="name-notice"></i>
                                </label>
                                <input type="text" id="name" class="form-input" required placeholder="请输入您的姓名">
                            </div>
                            <div class="form-group">
                                <label for="message" class="form-label">缅怀留言</label>
                                <textarea id="message-text" class="form-textarea" required placeholder="请输入您的缅怀留言..."></textarea>
                            </div>
                            <button type="submit" class="submit-btn">提交留言</button>
                        </form>
                    </div>
                    <div class="message-list-container">
                        <div class="message-list" id="message-list">
                            <!-- 留言将通过JS动态加载 -->
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </div>

    <!-- 其他页面内容 -->
    <div id="about-page" class="page-container">
        <div class="other-page-content">
            <a href="#home" class="back-btn" data-page="home"><i class="fas fa-arrow-left"></i> 返回首页</a>
            <h2>关于我们</h2>
            <p>本网站致力于纪念和缅怀伟大领袖毛泽东同志，传承红色基因，弘扬革命精神。我们通过展示毛主席的生平事迹、著作和思想，让更多人了解这位伟大领袖的历史贡献。</p>
            <p>我们的使命是让毛主席的伟大思想和精神在新时代继续发扬光大，激励一代又一代人为实现中华民族伟大复兴而努力奋斗。</p>
            <p>网站内容经过精心策划和整理，包括毛主席的光辉岁月、经典著作、诗词作品、历史图集等多个板块，全方位展示毛主席的伟大成就和思想精髓。</p>
            <p>我们坚持正确的历史观，以客观、真实、全面的方式呈现毛主席的历史地位和贡献，反对任何歪曲历史、否定伟人的错误言论。</p>
            <p>本网站由一批热爱祖国、崇敬毛主席的志愿者团队创建和维护，我们坚信毛主席的思想和精神将永远激励中国人民前进。</p>
        </div>
    </div>

    <div id="contact-page" class="page-container">
        <div class="other-page-content">
            <a href="#home" class="back-btn" data-page="home"><i class="fas fa-arrow-left"></i> 返回首页</a>
            <h2>联系我们</h2>
            <p>如果您对本网站有任何建议或意见，欢迎通过以下方式联系我们：</p>
            <p><strong>邮箱：</strong>People2025Web@yeah.net</p>
            <p><strong>地址：</strong>北京市东城区天安门广场毛主席纪念堂</p>
            <p><strong>工作时间：</strong>周一至周五 8:00-18:00</p>

            <h3>留言反馈</h3>
            <!-- 修改：将Cusdis嵌入代码改为中文 -->
            <div id="cusdis_thread"
                data-host="https://cusdis.com"
                data-app-id="037132ba-1543-48ee-ab2e-32b5c72ea60a"
                data-page-id="contact-page"
                data-page-url="https://yourwebsite.com/contact"
                data-page-title="联系我们 - 深切缅怀伟大领袖毛主席"
                data-theme="light"
                data-lang="zh-cn">
            </div>

            <p>我们将认真听取您的宝贵意见，不断完善网站内容和服务。同时，我们也欢迎社会各界人士提供与毛主席相关的历史资料和珍贵影像，共同丰富网站内容。</p>
            <p>请注意：所有联系方式和留言内容均需遵守国家法律法规，不得包含任何违法信息或不敬言论。对于违反规定的留言，我们将依法处理。</p>
        </div>
    </div>

    <div id="resources-page" class="page-container">
        <div class="other-page-content">
            <a href="#home" class="back-btn" data-page="home"><i class="fas fa-arrow-left"></i> 返回首页</a>
            <h2>资源中心</h2>
            <p>这里汇集了关于毛主席的各种学习资源，包括：</p>
            <div class="resource-grid">
                <div class="resource-card">
                    <h4>《毛泽东选集》</h4>
                    <p>收录了毛泽东同志在中国革命各个时期的重要著作、讲话、电报、书信等，是研究毛泽东思想的重要文献。</p>
                    <p><strong>获取方式：</strong>可在各大新华书店购买，或通过人民出版社官网在线订购。</p>
                </div>
                <div class="resource-card">
                    <h4>《毛泽东文集》</h4>
                    <p>收录了《毛泽东选集》以外的许多重要著作，包括讲话、谈话、批示、书信、题词等。</p>
                    <p><strong>获取方式：</strong>人民出版社出版，可在全国各大书店购买。</p>
                </div>
                <div class="resource-card">
                    <h4>《毛泽东年谱》</h4>
                    <p>详细记录了毛泽东同志一生的主要活动和思想发展历程，是研究毛泽东生平的重要参考资料。</p>
                    <p><strong>获取方式：</strong>中央文献出版社出版，可通过官方渠道购买。</p>
                </div>
                <div class="resource-card">
                    <h4>《毛泽东传》</h4>
                    <p>由中央文献研究室编写的权威传记，全面客观地反映了毛泽东同志伟大光辉的一生。</p>
                    <p><strong>获取方式：</strong>中央文献出版社出版，可在全国各大书店购买。</p>
                </div>
                <div class="resource-card">
                    <h4>《毛泽东诗词集》</h4>
                    <p>收录了毛泽东同志创作的67首诗词，展现了他作为伟大诗人的文学才华和革命情怀。</p>
                    <p><strong>获取方式：</strong>中央文献出版社出版，可在各大书店购买。</p>
                </div>
                <div class="resource-card">
                    <h4>《毛泽东著作选读》</h4>
                    <p>精选了毛泽东同志在各个历史时期的重要著作，是学习毛泽东思想的重要入门读物。</p>
                    <p><strong>获取方式：</strong>人民出版社出版，可在全国新华书店购买。</p>
                </div>
            </div>
            <p style="margin-top: 30px;">我们将持续更新资源内容，为您提供更全面的学习材料。所有资源均经过严格审核，确保内容准确、权威。</p>
        </div>
    </div>

    <div id="studies-page" class="page-container">
        <div class="other-page-content">
            <a href="#home" class="back-btn" data-page="home"><i class="fas fa-arrow-left"></i> 返回首页</a>
            <h2>学习园地</h2>
            <p>学习园地为您提供毛主席思想和理论的学习平台：</p>
            <div class="resource-grid">
                <div class="resource-card">
                    <h4>毛泽东思想核心要义</h4>
                    <p>系统学习毛泽东思想的形成过程、核心内容和历史地位。</p>
                    <p><strong>学习建议：</strong>建议从《实践论》、《矛盾论》等基础著作开始学习。</p>
                </div>
                <div class="resource-card">
                    <h4>重要论述摘编</h4>
                    <p>精选毛主席关于政治、军事、文化等方面的重要论述。</p>
                    <p><strong>学习建议：</strong>可结合历史背景理解这些论述的时代意义。</p>
                </div>
                <div class="resource-card">
                    <h4>学习心得交流</h4>
                    <p>分享学习毛主席著作和思想的心得体会和感悟。</p>
                    <p><strong>学习建议：</strong>建议定期组织学习讨论，交流学习心得。</p>
                </div>
                <div class="resource-card">
                    <h4>专题研讨活动</h4>
                    <p>定期举办线上专题研讨，深入探讨毛泽东思想。</p>
                    <p><strong>学习建议：</strong>关注本网站公告，及时参与专题研讨活动。</p>
                </div>
                <div class="resource-card">
                    <h4>历史背景解析</h4>
                    <p>结合历史背景，深入理解毛主席著作的时代意义。</p>
                    <p><strong>学习建议：</strong>建议先了解相关历史背景，再阅读原著。</p>
                </div>
                <div class="resource-card">
                    <h4>学习资料下载</h4>
                    <p>提供各类学习资料的下载服务，方便离线学习。</p>
                    <p><strong>学习建议：</strong>下载资料后制定学习计划，系统学习。</p>
                </div>
            </div>
            <p style="margin-top: 30px;">欢迎您在这里深入学习毛主席的伟大思想和理论，传承红色基因。请注意所有学习内容均需遵守国家法律法规，不得歪曲、篡改毛主席的思想理论。</p>
        </div>
    </div>

    <div id="events-page" class="page-container">
        <div class="other-page-content">
            <a href="#home" class="back-btn" data-page="home"><i class="fas fa-arrow-left"></i> 返回首页</a>
            <h2>纪念活动</h2>
            <p>我们定期举办各种纪念毛主席的活动：</p>
            <div class="resource-grid">
                <div class="resource-card">
                    <h4>毛主席诞辰纪念活动</h4>
                    <p>每年12月26日举办毛主席诞辰纪念活动，缅怀伟人。</p>
                    <p><strong>参与方式：</strong>关注本网站公告，了解具体活动安排。</p>
                </div>
                <div class="resource-card">
                    <h4>红色文化讲座</h4>
                    <p>邀请专家学者举办红色文化系列讲座，传承革命精神。</p>
                    <p><strong>参与方式：</strong>可通过本网站报名参加线上或线下讲座。</p>
                </div>
                <div class="resource-card">
                    <h4>革命历史展览</h4>
                    <p>举办毛主席生平事迹和革命历史专题展览。</p>
                    <p><strong>参与方式：</strong>关注本网站公告，了解展览时间和地点。</p>
                </div>
                <div class="resource-card">
                    <h4>学习研讨会</h4>
                    <p>组织学习毛主席著作和思想的专题研讨会。</p>
                    <p><strong>参与方式：</strong>可通过本网站报名参加研讨会。</p>
                </div>
                <div class="resource-card">
                    <h4>红色旅游活动</h4>
                    <p>组织参观毛主席故居、革命圣地等红色旅游活动。</p>
                    <p><strong>参与方式：</strong>关注本网站公告，了解活动安排和报名方式。</p>
                </div>
                <div class="resource-card">
                    <h4>文艺汇演</h4>
                    <p>举办纪念毛主席的文艺汇演，演唱红色经典歌曲。</p>
                    <p><strong>参与方式：</strong>关注本网站公告，了解演出时间和地点。</p>
                </div>
            </div>
            <p style="margin-top: 30px;">关注我们的最新活动信息，共同缅怀伟大领袖。所有活动均需遵守国家法律法规，不得包含任何违法内容。</p>
        </div>
    </div>

    <div id="disclaimer-page" class="page-container">
        <div class="other-page-content">
            <a href="#home" class="back-btn" data-page="home"><i class="fas fa-arrow-left"></i> 返回首页</a>
            <h2>免责声明</h2>
            <p>1. 本网站为纪念性网站，旨在传播毛泽东同志的伟大思想和精神，所有内容均以尊重历史、客观真实为原则。</p>
            <p>2. 本网站引用的历史资料、图片等均来自公开渠道，如有版权问题，请及时联系我们，我们将立即处理。</p>
            <p>3. 本网站提供的学习资源仅供参考，不构成任何形式的政治主张或政策建议。</p>
            <p>4. 用户在本网站发表的留言内容需符合国家法律法规，不得包含违法信息。本网站有权依法处理违法违规内容。</p>
            <p>5. 本网站不保证所有信息的绝对准确性和完整性，用户在使用网站内容时应自行判断。</p>
            <p>6. 对于因使用本网站内容而产生的任何直接或间接损失，本网站不承担任何责任。</p>
            <p>7. 本网站保留对免责声明条款的修改权，修改后的条款将在网站上公布，不另行通知。</p>
            <p>8. 如果您继续使用本网站，即表示您接受本免责声明的所有条款。</p>
            <p>9. 本网站严格遵守中华人民共和国相关法律法规，坚决维护国家利益和民族尊严。</p>
            <p>10. 本网站坚决拥护中国共产党的领导，坚定不移地走中国特色社会主义道路。</p>
        </div>
    </div>

    <!-- 文档详情页面 -->
    <div id="document1-page" class="page-container">
        <div class="other-page-content">
            <a href="#home" class="back-btn" data-page="home"><i class="fas fa-arrow-left"></i> 返回首页</a>
            <h2>《实践论》</h2>
            <div class="document-detail">
                <img src="2.jpg" alt="实践论" class="document-cover">
                <div class="document-info">
                    <h3>《实践论》</h3>
                    <div class="document-meta">
                        <span><i class="fas fa-calendar-alt"></i> 1937年7月</span>
                        <span><i class="fas fa-book"></i> 哲学著作</span>
                        <span><i class="fas fa-file-alt"></i> 约1.2万字</span>
                    </div>
                    <p class="document-description">《实践论》是毛泽东同志关于马克思主义认识论的代表著作，写于1937年7月。它用马克思主义的认识论观点揭露党内的教条主义和经验主义，特别是教条主义的主观主义错误。这部著作是毛泽东哲学思想的重要组成部分，对中国革命和建设具有重要指导意义。</p>
                    <div class="document-chapters">
                        <h4>主要内容</h4>
                        <ul>
                            <li>实践是认识的来源和基础</li>
                            <li>实践是认识发展的动力</li>
                            <li>实践是检验认识真理性的标准</li>
                            <li>实践是认识的目的</li>
                            <li>认识过程的两个阶段：感性认识和理性认识</li>
                            <li>认识运动的辩证发展过程</li>
                        </ul>
                    </div>
                    <div class="document-chapters">
                        <h4>历史意义</h4>
                        <p>《实践论》为中国共产党确立实事求是的思想路线奠定了理论基础，对纠正党内主观主义、教条主义错误具有重要作用。它丰富和发展了马克思主义认识论，是毛泽东思想的重要组成部分。</p>
                    </div>
                    <div class="document-chapters">
                        <h4>获取方式</h4>
                        <p>《实践论》收录于《毛泽东选集》第一卷，可在全国各大新华书店购买，或通过人民出版社官网在线订购。</p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div id="document2-page" class="page-container">
        <div class="other-page-content">
            <a href="#home" class="back-btn" data-page="home"><i class="fas fa-arrow-left"></i> 返回首页</a>
            <h2>《矛盾论》</h2>
            <div class="document-detail">
                <img src="3.jpg" alt="矛盾论" class="document-cover">
                <div class="document-info">
                    <h3>《矛盾论》</h3>
                    <div class="document-meta">
                        <span><i class="fas fa-calendar-alt"></i> 1937年8月</span>
                        <span><i class="fas fa-book"></i> 哲学著作</span>
                        <span><i class="fas fa-file-alt"></i> 约1.5万字</span>
                    </div>
                    <p class="document-description">《矛盾论》是毛泽东哲学思想的代表性著作，写于1937年8月。它是毛泽东继《实践论》之后，为了克服存在于中国共产党内的严重的教条主义思想而写的。这部著作系统地阐述了唯物辩证法的核心——对立统一规律，是毛泽东哲学思想的又一重要文献。</p>
                    <div class="document-chapters">
                        <h4>主要内容</h4>
                        <ul>
                            <li>两种宇宙观：形而上学和辩证法</li>
                            <li>矛盾的普遍性和特殊性</li>
                            <li>主要矛盾和矛盾的主要方面</li>
                            <li>矛盾诸方面的同一性和斗争性</li>
                            <li>对抗在矛盾中的地位</li>
                        </ul>
                    </div>
                    <div class="document-chapters">
                        <h4>历史意义</h4>
                        <p>《矛盾论》为中国共产党人提供了科学的世界观和方法论，对于分析和解决中国革命和建设中的各种复杂问题具有重要指导意义。它丰富和发展了马克思主义辩证法，是毛泽东思想理论体系的重要组成部分。</p>
                    </div>
                    <div class="document-chapters">
                        <h4>获取方式</h4>
                        <p>《矛盾论》收录于《毛泽东选集》第一卷，可在全国各大新华书店购买，或通过人民出版社官网在线订购。</p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div id="document3-page" class="page-container">
        <div class="other-page-content">
            <a href="#home" class="back-btn" data-page="home"><i class="fas fa-arrow-left"></i> 返回首页</a>
            <h2>《在延安文艺座谈会上的讲话》</h2>
            <div class="document-detail">
                <img src="4.jpg" alt="在延安文艺座谈会上的讲话" class="document-cover">
                <div class="document-info">
                    <h3>《在延安文艺座谈会上的讲话》</h3>
                    <div class="document-meta">
                        <span><i class="fas fa-calendar-alt"></i> 1942年5月</span>
                        <span><i class="fas fa-book"></i> 文艺理论著作</span>
                        <span><i class="fas fa-file-alt"></i> 约2万字</span>
                    </div>
                    <p class="document-description">1942年5月，毛泽东同志在延安文艺座谈会上发表重要讲话，提出了文艺为工农兵服务的方针，强调文艺工作者必须深入群众、深入实际斗争。这篇讲话是中国革命文艺发展的纲领性文献，对新中国文艺事业的发展产生了深远影响。</p>
                    <div class="document-chapters">
                        <h4>主要内容</h4>
                        <ul>
                            <li>文艺为工农兵服务的方向</li>
                            <li>文艺工作者的立场和态度问题</li>
                            <li>文艺的普及与提高的关系</li>
                            <li>文艺批评的政治标准和艺术标准</li>
                            <li>文艺与政治的关系</li>
                            <li>文艺的民族形式和民族风格</li>
                        </ul>
                    </div>
                    <div class="document-chapters">
                        <h4>历史意义</h4>
                        <p>《在延安文艺座谈会上的讲话》确立了中国革命文艺的基本方针，为新中国文艺事业的发展指明了方向。它推动了中国文艺的大众化、民族化进程，培养了一大批为人民服务的文艺工作者，创作了大量反映人民生活和革命斗争的文艺作品。</p>
                    </div>
                    <div class="document-chapters">
                        <h4>获取方式</h4>
                        <p>《在延安文艺座谈会上的讲话》收录于《毛泽东选集》第三卷，可在全国各大新华书店购买，或通过人民出版社官网在线订购。</p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div id="document4-page" class="page-container">
        <div class="other-page-content">
            <a href="#home" class="back-btn" data-page="home"><i class="fas fa-arrow-left"></i> 返回首页</a>
            <h2>《论持久战》</h2>
            <div class="document-detail">
                <img src="5.jpg" alt="论持久战" class="document-cover">
                <div class="document-info">
                    <h3>《论持久战》</h3>
                    <div class="document-meta">
                        <span><i class="fas fa-calendar-alt"></i> 1938年5月</span>
                        <span><i class="fas fa-book"></i> 军事理论著作</span>
                        <span><i class="fas fa-file-alt"></i> 约5万字</span>
                    </div>
                    <p class="document-description">《论持久战》是毛泽东同志于1938年5月26日至6月3日在延安抗日战争研究会上的讲演，系统地阐述了中国实行持久战以获得对日作战胜利的战略。这部著作科学预见了抗日战争的发展过程，批驳了"亡国论"和"速胜论"的错误观点，为中国人民争取抗日战争的胜利指明了方向。</p>
                    <div class="document-chapters">
                        <h4>主要内容</h4>
                        <ul>
                            <li>抗日战争是持久战，最后胜利是中国的</li>
                            <li>持久战的三个阶段：战略防御、战略相持、战略反攻</li>
                            <li>兵民是胜利之本</li>
                            <li>战争的伟力之最深厚的根源存在于民众之中</li>
                            <li>主动性、灵活性、计划性</li>
                            <li>运动战、游击战、阵地战</li>
                        </ul>
                    </div>
                    <div class="document-chapters">
                        <h4>历史意义</h4>
                        <p>《论持久战》是毛泽东军事思想的杰出代表，不仅对中国人民抗日战争的胜利起到了重要的指导作用，而且对世界被压迫民族的解放斗争产生了深远影响。它丰富和发展了马克思主义军事理论，是毛泽东思想的重要组成部分。</p>
                    </div>
                    <div class="document-chapters">
                        <h4>获取方式</h4>
                        <p>《论持久战》收录于《毛泽东选集》第二卷，可在全国各大新华书店购买，或通过人民出版社官网在线订购。</p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- 页脚 -->
    <footer class="footer">
        <div class="footer-content">
            <div class="footer-column footer-about">
                <h3>深切缅怀</h3>
                <p>本网站致力于纪念和缅怀伟大领袖毛泽东同志，传承红色基因，弘扬革命精神。我们通过展示毛主席的生平事迹、著作和思想，让更多人了解这位伟大领袖的历史贡献。</p>
            </div>
            <div class="footer-column">
                <h3>网站导航</h3>
                <ul class="footer-links">
                    <li><a href="#tribute" data-page="tribute"><i class="fas fa-star"></i> 致敬英烈</a></li>
                    <li><a href="#home" data-page="home"><i class="fas fa-home"></i> 首页</a></li>
                    <li><a href="#timeline" data-page="home" data-scroll="timeline"><i class="fas fa-history"></i> 光辉岁月</a></li>
                    <li><a href="#documents" data-page="home" data-scroll="documents"><i class="fas fa-book"></i> 经典著作</a></li>
                </ul>
            </div>
            <div class="footer-column">
                <h3>相关资源</h3>
                <ul class="footer-links">
                    <li><a href="#poetry" data-page="home" data-scroll="poetry"><i class="fas fa-pen-fancy"></i> 诗词作品</a></li>
                    <li><a href="#gallery" data-page="home" data-scroll="gallery"><i class="fas fa-images"></i> 历史图集</a></li>
                    <li><a href="#videos" data-page="home" data-scroll="videos"><i class="fas fa-video"></i> 珍贵影像</a></li>
                    <li><a href="#message" data-page="home" data-scroll="message"><i class="fas fa-comment"></i> 留言缅怀</a></li>
                </ul>
            </div>
            <div class="footer-column footer-contact">
                <h3>联系我们</h3>
                <p><i class="fas fa-envelope"></i> People2025Web@yeah.net</p>
                <p><i class="fas fa-map-marker-alt"></i> 北京市东城区天安门广场毛主席纪念堂</p>
                <p><i class="fas fa-clock"></i> 周一至周五 8:00-18:00</p>
            </div>
        </div>
        <div class="footer-bottom">
            <div class="footer-bottom-links">
                <a href="#home" data-page="home">首页</a>
                <a href="#about" data-page="about">关于我们</a>
                <a href="#contact" data-page="contact">联系我们</a>
                <a href="#disclaimer" data-page="disclaimer">免责声明</a>
            </div>
            <p>© 2025 深切缅怀伟大领袖毛主席 - 纪念网站 | 设计灵感源于对毛主席的崇敬与怀念</p>
        </div>
    </footer>

    <!-- 献花效果容器 -->
    <div class="flower-effect" id="flower-effect"></div>

    <!-- 视频模态框 -->
    <div class="modal" id="video-modal">
        <div class="modal-content" style="max-width: 800px;">
            <div class="modal-header">
                <h3 class="modal-title" id="video-modal-title">视频播放</h3>
                <button class="close-btn" id="close-video-modal">&times;</button>
            </div>
            <div class="modal-body">
                <video id="modal-video" controls style="width: 100%;">
                    您的浏览器不支持视频播放。
                </video>
            </div>
        </div>
    </div>

    <script>
        // 移动端导航菜单切换 - 使用新的汉堡菜单
        const hamburger = document.querySelector('.hamburger');
        const navMenu = document.querySelector('.nav-menu');
        
        hamburger.addEventListener('click', () => {
            navMenu.classList.toggle('active');
            hamburger.classList.toggle('active');
        });
        
        // 点击导航链接后关闭移动端菜单
        document.querySelectorAll('.nav-link, .dropdown-menu a').forEach(link => {
            link.addEventListener('click', (e) => {
                // 检查是否是下拉菜单的父链接
                if (link.nextElementSibling && link.nextElementSibling.classList.contains('dropdown-menu')) {
                    e.preventDefault();
                    return;
                }
                
                // 关闭移动端导航菜单
                navMenu.classList.remove('active');
                hamburger.classList.remove('active');
                
                // 更新导航链接激活状态
                document.querySelectorAll('.nav-link').forEach(item => {
                    item.classList.remove('active');
                });
                
                // 只有主导航链接才设置激活状态
                if (link.classList.contains('nav-link')) {
                    link.classList.add('active');
                }
            });
        });
        
        // 页面路由功能
        let lastScrollPosition = 0; // 记录滚动位置
        
        function navigateToPage(pageId, scrollToSection = null) {
            // 记录当前页面的滚动位置
            if (document.querySelector('.page-container.active')) {
                lastScrollPosition = document.querySelector('.page-container.active').scrollTop;
            }
            
            // 隐藏所有页面
            document.querySelectorAll('.page-container').forEach(page => {
                page.classList.remove('active');
            });
            
            // 显示目标页面
            const targetPage = document.getElementById(pageId + '-page');
            if (targetPage) {
                targetPage.classList.add('active');
                
                // 如果是回到首页且有需要滚动到的区域
                if (pageId === 'home' && scrollToSection) {
                    // 等待页面渲染完成
                    setTimeout(() => {
                        const section = document.getElementById(scrollToSection);
                        if (section) {
                            section.scrollIntoView({ behavior: 'smooth' });
                        }
                    }, 100);
                } else {
                    // 否则滚动到顶部
                    window.scrollTo(0, 0);
                    targetPage.scrollTop = 0;
                }
                
                // 特殊处理：如果切换到首页，确保页面内容正确显示
                if (pageId === 'home') {
                    document.body.style.overflow = 'auto';
                } else {
                    // 其他页面确保可以滚动
                    document.body.style.overflow = 'auto';
                }
            } else {
                // 如果没有找到目标页面，默认显示首页
                document.getElementById('home-page').classList.add('active');
            }
            
            // 更新导航链接激活状态
            document.querySelectorAll('.nav-link').forEach(link => {
                link.classList.remove('active');
                if (link.getAttribute('data-page') === pageId) {
                    link.classList.add('active');
                }
            });
        }
        
        // 为所有页面链接添加事件处理
        document.querySelectorAll('[data-page]').forEach(link => {
            link.addEventListener('click', (e) => {
                e.preventDefault();
                const pageId = link.getAttribute('data-page');
                const scrollToSection = link.getAttribute('data-scroll');
                
                navigateToPage(pageId, scrollToSection);
                
                // 更新URL
                window.history.pushState({page: pageId, scroll: scrollToSection}, '', `#${pageId}`);
            });
        });
        
        // 处理浏览器前进后退按钮
        window.addEventListener('popstate', (e) => {
            const pageId = window.location.hash.substring(1) || 'home';
            const scrollToSection = e.state?.scroll || null;
            navigateToPage(pageId, scrollToSection);
        });
        
        // 初始页面加载
        window.addEventListener('load', () => {
            const pageId = window.location.hash.substring(1) || 'home';
            navigateToPage(pageId);
            
            // 确保页面内容正确显示
            setTimeout(() => {
                document.body.style.overflow = 'auto';
            }, 100);
            
            // 初始化献花计数
            updateFlowerCount();
            
            // 初始化历史图集自动滚动
            initGalleryAutoScroll();
            
            // 初始化音乐播放器
            initMusicPlayer();
            
            // 初始化留言提示
            initMessageNotice();
            
            // 初始化视频点击事件
            initVideoButtons();
            
            // 初始化历史图集点击事件
            initGalleryClick();
        });
        
        // 献花功能 - 增加每日限制
        const flowerButton = document.getElementById('flower-button');
        const flowerMessage = document.getElementById('flower-message');
        const flowerEffect = document.getElementById('flower-effect');
        const flowerPersonalCount = document.getElementById('flower-personal-count');
        
        function updateFlowerCount() {
            const flowerData = JSON.parse(localStorage.getItem('personalFlowerData')) || {count: 0, lastDate: null};
            flowerPersonalCount.textContent = flowerData.count;
        }
        
        function createFlower() {
            const flower = document.createElement('div');
            flower.className = 'flower';
            flower.innerHTML = '<i class="fas fa-fan"></i>';
            
            // 随机位置
            const left = Math.random() * 100;
            flower.style.left = `${left}%`;
            
            // 随机大小
            const size = Math.random() * 2 + 1;
            flower.style.fontSize = `${size}rem`;
            
            // 随机旋转
            const rotation = Math.random() * 360;
            flower.style.transform = `rotate(${rotation}deg)`;
            
            flowerEffect.appendChild(flower);
            
            // 动画结束后移除元素
            setTimeout(() => {
                flower.remove();
            }, 5000);
        }
        
        flowerButton.addEventListener('click', () => {
            // 获取当前日期
            const today = new Date().toDateString();
            // 获取个人献花数据
            let flowerData = JSON.parse(localStorage.getItem('personalFlowerData')) || {count: 0, lastDate: null};
            
            // 检查是否是同一天
            if (flowerData.lastDate === today) {
                flowerMessage.textContent = "今天已经献过花了，请明天再来！";
                flowerMessage.className = 'flower-message warning';
                flowerMessage.style.display = 'block';
                
                // 3秒后隐藏消息
                setTimeout(() => {
                    flowerMessage.style.display = 'none';
                }, 3000);
                return;
            }
            
            // 增加献花次数
            flowerData.count++;
            flowerData.lastDate = today;
            localStorage.setItem('personalFlowerData', JSON.stringify(flowerData));
            
            // 更新计数显示
            flowerPersonalCount.textContent = flowerData.count;
            
            // 创建花朵动画
            for (let i = 0; i < 10; i++) {
                setTimeout(() => {
                    createFlower();
                }, i * 200);
            }
            
            // 显示感谢信息
            flowerMessage.textContent = "感谢您的缅怀之情！您的鲜花已敬献。";
            flowerMessage.className = 'flower-message';
            flowerMessage.style.display = 'block';
            
            // 添加动画效果
            flowerButton.style.transform = 'scale(0.95)';
            setTimeout(() => {
                flowerButton.style.transform = '';
            }, 150);
            
            // 3秒后隐藏消息
            setTimeout(() => {
                flowerMessage.style.display = 'none';
            }, 3000);
        });
        
        // 时间线动画
        const timelineItems = document.querySelectorAll('.timeline-item');
        
        function checkTimelineScroll() {
            const triggerBottom = window.innerHeight * 0.8;
            
            timelineItems.forEach(item => {
                const itemTop = item.getBoundingClientRect().top;
                
                if (itemTop < triggerBottom) {
                    item.style.opacity = '1';
                    item.style.transform = 'translateY(0)';
                }
            });
        }
        
        // 初始检查并监听滚动
        window.addEventListener('scroll', checkTimelineScroll);
        window.addEventListener('load', checkTimelineScroll);
        
        // 诗词切换 - 增加到30首
        const poetryTitle = document.getElementById('poem-title');
        const poetryContent = document.getElementById('poem-content');
        const prevButton = document.getElementById('prev-poem');
        const nextButton = document.getElementById('next-poem');
        const poemCounter = document.getElementById('poem-counter');
        
        const poems = [
            {
                title: '沁园春·雪',
                content: `北国风光，千里冰封，万里雪飘。<br>
                望长城内外，惟余莽莽；大河上下，顿失滔滔。<br>
                山舞银蛇，原驰蜡象，欲与天公试比高。<br>
                须晴日，看红装素裹，分外妖娆。<br><br>
                江山如此多娇，引无数英雄竞折腰。<br>
                惜秦皇汉武，略输文采；唐宗宋祖，稍逊风骚。<br>
                一代天骄，成吉思汗，只识弯弓射大雕。<br>
                俱往矣，数风流人物，还看今朝。`
            },
            {
                title: '七律·长征',
                content: `红军不怕远征难，万水千山只等闲。<br>
                五岭逶迤腾细浪，乌蒙磅礴走泥丸。<br>
                金沙水拍云崖暖，大渡桥横铁索寒。<br>
                更喜岷山千里雪，三军过后尽开颜。`
            },
            {
                title: '卜算子·咏梅',
                content: `风雨送春归，飞雪迎春到。<br>
                已是悬崖百丈冰，犹有花枝俏。<br><br>
                俏也不争春，只把春来报。<br>
                待到山花烂漫时，她在丛中笑。`
            },
            {
                title: '沁园春·长沙',
                content: `独立寒秋，湘江北去，橘子洲头。<br>
                看万山红遍，层林尽染；漫江碧透，百舸争流。<br>
                鹰击长空，鱼翔浅底，万类霜天竞自由。<br>
                怅寥廓，问苍茫大地，谁主沉浮？<br><br>
                携来百侣曾游，忆往昔峥嵘岁月稠。<br>
                恰同学少年，风华正茂；书生意气，挥斥方遒。<br>
                指点江山，激扬文字，粪土当年万户侯。<br>
                曾记否，到中流击水，浪遏飞舟？`
            },
            {
                title: '忆秦娥·娄山关',
                content: `西风烈，长空雁叫霜晨月。<br>
                霜晨月，马蹄声碎，喇叭声咽。<br><br>
                雄关漫道真如铁，而今迈步从头越。<br>
                从头越，苍山如海，残阳如血。`
            },
            {
                title: '清平乐·六盘山',
                content: `天高云淡，望断南飞雁。<br>
                不到长城非好汉，屈指行程二万。<br><br>
                六盘山上高峰，红旗漫卷西风。<br>
                今日长缨在手，何时缚住苍龙？`
            },
            {
                title: '水调歌头·游泳',
                content: `才饮长沙水，又食武昌鱼。<br>
                万里长江横渡，极目楚天舒。<br>
                不管风吹浪打，胜似闲庭信步，今日得宽馀。<br>
                子在川上曰：逝者如斯夫！<br><br>
                风樯动，龟蛇静，起宏图。<br>
                一桥飞架南北，天堑变通途。<br>
                更立西江石壁，截断巫山云雨，高峡出平湖。<br>
                神女应无恙，当惊世界殊。`
            },
            {
                title: '七律·人民解放军占领南京',
                content: `钟山风雨起苍黄，百万雄师过大江。<br>
                虎踞龙盘今胜昔，天翻地覆慨而慷。<br>
                宜将剩勇追穷寇，不可沽名学霸王。<br>
                天若有情天亦老，人间正道是沧桑。`
            },
            {
                title: '七律·到韶山',
                content: `别梦依稀咒逝川，故园三十二年前。<br>
                红旗卷起农奴戟，黑手高悬霸主鞭。<br>
                为有牺牲多壮志，敢教日月换新天。<br>
                喜看稻菽千重浪，遍地英雄下夕烟。`
            },
            {
                title: '浪淘沙·北戴河',
                content: `大雨落幽燕，白浪滔天，秦皇岛外打鱼船。<br>
                一片汪洋都不见，知向谁边？<br><br>
                往事越千年，魏武挥鞭，东临碣石有遗篇。<br>
                萧瑟秋风今又是，换了人间。`
            },
            {
                title: '七绝·为女民兵题照',
                content: `飒爽英姿五尺枪，曙光初照演兵场。<br>
                中华儿女多奇志，不爱红装爱武装。`
            },
            {
                title: '七律·答友人',
                content: `九嶷山上白云飞，帝子乘风下翠微。<br>
                斑竹一枝千滴泪，红霞万朵百重衣。<br>
                洞庭波涌连天雪，长岛人歌动地诗。<br>
                我欲因之梦寥廓，芙蓉国里尽朝晖。`
            },
            {
                title: '七律·和郭沫若同志',
                content: `一从大地起风雷，便有精生白骨堆。<br>
                僧是愚氓犹可训，妖为鬼蜮必成灾。<br>
                金猴奋起千钧棒，玉宇澄清万里埃。<br>
                今日欢呼孙大圣，只缘妖雾又重来。`
            },
            {
                title: '念奴娇·昆仑',
                content: `横空出世，莽昆仑，阅尽人间春色。<br>
                飞起玉龙三百万，搅得周天寒彻。<br>
                夏日消溶，江河横溢，人或为鱼鳖。<br>
                千秋功罪，谁人曾与评说？<br><br>
                而今我谓昆仑：不要这高，不要这多雪。<br>
                安得倚天抽宝剑，把汝裁为三截？<br>
                一截遗欧，一截赠美，一截还东国。<br>
                太平世界，环球同此凉热。`
            },
            {
                title: '七律·登庐山',
                content: `一山飞峙大江边，跃上葱茏四百旋。<br>
                冷眼向洋看世界，热风吹雨洒江天。<br>
                云横九派浮黄鹤，浪下三吴起白烟。<br>
                陶令不知何处去，桃花源里可耕田？`
            },
            {
                title: '七律·冬云',
                content: `雪压冬云白絮飞，万花纷谢一时稀。<br>
                高天滚滚寒流急，大地微微暖气吹。<br>
                独有英雄驱虎豹，更无豪杰怕熊罴。<br>
                梅花欢喜漫天雪，冻死苍蝇未足奇。`
            },
            {
                title: '七律·和周世钊同志',
                content: `春风浩荡暂徘徊，又踏层峰望眼开。<br>
                风起绿洲吹浪去，雨从青野上山来。<br>
                尊前谈笑人依旧，域外鸡虫事可哀。<br>
                莫叹韶华容易逝，卅年仍到赫曦台。`
            },
            {
                title: '七绝·为李进同志题所摄庐山仙人洞照',
                content: `暮色苍茫看劲松，乱云飞渡仍从容。<br>
                天生一个仙人洞，无限风光在险峰。`
            },
            {
                title: '七律·吊罗荣桓同志',
                content: `记得当年草上飞，红军队里每相违。<br>
                长征不是难堪日，战锦方为大问题。<br>
                斥鷃每闻欺大鸟，昆鸡长笑老鹰非。<br>
                君今不幸离人世，国有疑难可问谁？`
            },
            {
                title: '满江红·和郭沫若同志',
                content: `小小寰球，有几个苍蝇碰壁。<br>
                嗡嗡叫，几声凄厉，几声抽泣。<br>
                蚂蚁缘槐夸大国，蚍蜉撼树谈何易。<br>
                正西风落叶下长安，飞鸣镝。<br><br>
                多少事，从来急；天地转，光阴迫。<br>
                一万年太久，只争朝夕。<br>
                四海翻腾云水怒，五洲震荡风雷激。<br>
                要扫除一切害人虫，全无敌。`
            },
            {
                title: '七律·洪都',
                content: `到得洪都又一年，祖生击楫至今传。<br>
                闻鸡久听南天雨，立马曾挥北地鞭。<br>
                鬓雪飞来成废料，彩云长在有新天。<br>
                年年后浪推前浪，江草江花处处鲜。`
            },
            {
                title: '七绝·观潮',
                content: `千里波涛滚滚来，雪花飞向钓鱼台。<br>
                人山纷赞阵容阔，铁马从容杀敌回。`
            },
            {
                title: '七律·有所思',
                content: `正是神都有事时，又来南国踏芳枝。<br>
                青松怒向苍天发，败叶纷随碧水驰。<br>
                一阵风雷惊世界，满街红绿走旌旗。<br>
                凭阑静听潇潇雨，故国人民有所思。`
            },
            {
                title: '七律·读《封建论》呈郭老',
                content: `劝君少骂秦始皇，焚坑事业要商量。<br>
                祖龙魂死秦犹在，孔学名高实秕糠。<br>
                百代都行秦政法，十批不是好文章。<br>
                熟读唐人封建论，莫从子厚返文王。`
            },
            {
                title: '五律·看山',
                content: `三上北高峰，杭州一望空。<br>
                飞凤亭边树，桃花岭上风。<br>
                热来寻扇子，冷去对佳人。<br>
                一片飘飘下，欢迎有晚鹰。`
            },
            {
                title: '七绝·屈原',
                content: `屈子当年赋楚骚，手中握有杀人刀。<br>
                艾萧太盛椒兰少，一跃冲向万里涛。`
            },
            {
                title: '七绝·纪念鲁迅八十寿辰',
                content: `博大胆识铁石坚，刀光剑影任翔旋。<br>
                龙华喋血不眠夜，犹制小诗赋管弦。`
            },
            {
                title: '七律·咏贾谊',
                content: `少年倜傥廊庙才，壮志未酬事堪哀。<br>
                胸罗文章兵百万，胆照华国树千台。<br>
                雄英无计倾圣主，高节终竟受疑猜。<br>
                千古同惜长沙傅，空白汨罗步尘埃.`
            },
            {
                title: '七绝·刘蕡',
                content: `千载长天起大云，中唐俊伟有刘蕡。<br>
                孤鸿铩羽悲鸣镝，万马齐喑叫一声。`
            },
            {
                title: '七律·读报有感',
                content: `反苏忆昔闹群蛙，今日欣看大反华。<br>
                恶煞腐心兴鼓吹，凶神张口吐烟霞。<br>
                神州岂止千重恶，赤县原藏万种邪。<br>
                遍寻全球侵略者，惟余此处一孤家。`
            }
        ];
        
        let currentPoemIndex = 0;
        
        function updatePoem() {
            poetryTitle.textContent = poems[currentPoemIndex].title;
            poetryContent.innerHTML = poems[currentPoemIndex].content;
            poemCounter.textContent = `${currentPoemIndex + 1}/${poems.length}`;
            
            // 添加淡入动画
            poetryTitle.style.animation = 'fadeInUp 0.5s ease';
            poetryContent.style.animation = 'fadeInUp 0.5s ease 0.2s both';
            
            // 重置动画
            setTimeout(() => {
                poetryTitle.style.animation = '';
                poetryContent.style.animation = '';
            }, 700);
        }
        
        prevButton.addEventListener('click', (e) => {
            e.preventDefault();
            currentPoemIndex = (currentPoemIndex - 1 + poems.length) % poems.length;
            updatePoem();
        });
        
        nextButton.addEventListener('click', (e) => {
            e.preventDefault();
            currentPoemIndex = (currentPoemIndex + 1) % poems.length;
            updatePoem();
        });
        
        // 历史图集自动滚动
        function initGalleryAutoScroll() {
            const galleryTrack = document.getElementById('gallery-track');
            // 复制一份内容以实现无缝滚动
            galleryTrack.innerHTML += galleryTrack.innerHTML;
        }
        
        // 历史图集点击显示/隐藏描述
        function initGalleryClick() {
            // 为每个图集项添加点击事件
            document.querySelectorAll('.gallery-item').forEach(item => {
                item.addEventListener('click', function(e) {
                    e.stopPropagation(); // 阻止事件冒泡
                    
                    // 切换当前项的active类
                    this.classList.toggle('active');
                    
                    // 关闭其他图集项的描述
                    document.querySelectorAll('.gallery-item').forEach(otherItem => {
                        if (otherItem !== this) {
                            otherItem.classList.remove('active');
                        }
                    });
                });
            });
            
            // 点击页面其他地方关闭所有描述
            document.addEventListener('click', function() {
                document.querySelectorAll('.gallery-item').forEach(item => {
                    item.classList.remove('active');
                });
            });
        }
        
        // 视频按钮初始化
        function initVideoButtons() {
            const videoModal = document.getElementById('video-modal');
            const modalVideo = document.getElementById('modal-video');
            const videoModalTitle = document.getElementById('video-modal-title');
            const closeVideoModal = document.getElementById('close-video-modal');
            const bgMusic = document.getElementById('bg-music');
            const playBtn = document.getElementById('play-btn');
            
            document.querySelectorAll('.video-play-btn').forEach(btn => {
                btn.addEventListener('click', function() {
                    const videoSrc = this.getAttribute('data-video');
                    const videoItem = this.closest('.video-item');
                    const videoTitle = videoItem.querySelector('.video-title').textContent;
                    
                    // 设置视频源和标题
                    modalVideo.src = videoSrc;
                    videoModalTitle.textContent = videoTitle;
                    
                    // 暂停背景音乐并更新播放器状态
                    if (!bgMusic.paused) {
                        bgMusic.pause();
                        playBtn.innerHTML = '<i class="fas fa-play"></i>';
                    }
                    
                    // 显示模态框
                    videoModal.style.display = 'flex';
                    
                    // 播放视频
                    modalVideo.play();
                });
            });
            
            // 关闭视频模态框
            closeVideoModal.addEventListener('click', () => {
                videoModal.style.display = 'none';
                modalVideo.pause();
                modalVideo.src = '';
            });
            
            // 点击模态框外部关闭
            window.addEventListener('click', (e) => {
                if (e.target === videoModal) {
                    videoModal.style.display = 'none';
                    modalVideo.pause();
                    modalVideo.src = '';
                }
            });
        }
        
        // 音乐播放器
        function initMusicPlayer() {
            const playBtn = document.getElementById('play-btn');
            const bgMusic = document.getElementById('bg-music');
            
            // 页面加载后尝试自动播放背景音乐（延迟1秒）
            window.addEventListener('load', function() {
                setTimeout(() => {
                    // 创建一个用户交互事件来解锁音频自动播放
                    document.body.addEventListener('click', function enableAutoplay() {
                        bgMusic.play().then(() => {
                            playBtn.innerHTML = '<i class="fas fa-pause"></i>';
                        }).catch(e => {
                            console.log('自动播放被阻止，需要用户交互');
                        });
                        // 移除事件监听器，避免重复执行
                        document.body.removeEventListener('click', enableAutoplay);
                    }, { once: true });
                    
                    // 如果用户不点击，则在页面加载后3秒尝试自动播放
                    setTimeout(() => {
                        bgMusic.play().then(() => {
                            playBtn.innerHTML = '<i class="fas fa-pause"></i>';
                        }).catch(e => {
                            console.log('自动播放被阻止');
                        });
                    }, 3000);
                }, 1000);
            });
            
            playBtn.addEventListener('click', () => {
                if (bgMusic.paused) {
                    bgMusic.play();
                    playBtn.innerHTML = '<i class="fas fa-pause"></i>';
                } else {
                    bgMusic.pause();
                    playBtn.innerHTML = '<i class="fas fa-play"></i>';
                }
            });
            
            // 页面失去焦点时暂停音乐
            document.addEventListener('visibilitychange', function() {
                if (document.hidden) {
                    bgMusic.pause();
                    playBtn.innerHTML = '<i class="fas fa-play"></i>';
                }
            });
        }
        
        // 留言提示弹窗
        function initMessageNotice() {
            const noticeIcon = document.getElementById('name-notice');
            const modal = document.getElementById('notice-modal');
            const closeModal = document.getElementById('close-modal');
            const confirmNotice = document.getElementById('confirm-notice');
            
            noticeIcon.addEventListener('click', (e) => {
                e.preventDefault();
                e.stopPropagation(); // 阻止事件冒泡
                modal.style.display = 'flex';
            });
            
            closeModal.addEventListener('click', () => {
                modal.style.display = 'none';
            });
            
            confirmNotice.addEventListener('click', () => {
                modal.style.display = 'none';
            });
            
            // 点击模态框外部关闭
            window.addEventListener('click', (e) => {
                if (e.target === modal) {
                    modal.style.display = 'none';
                }
            });
        }
        
        // 留言提交
        const messageForm = document.getElementById('message-form');
        const messageList = document.getElementById('message-list');
        const messageSuccess = document.getElementById('message-success');
        
        // 从本地存储加载留言
        function loadMessages() {
            const messages = JSON.parse(localStorage.getItem('messages')) || [];
            messageList.innerHTML = '';
            
            if (messages.length === 0) {
                messageList.innerHTML = '<p style="text-align: center; color: #888;">暂无留言，成为第一个留言的人吧！</p>';
                return;
            }
            
            messages.forEach(msg => {
                const newMessage = document.createElement('div');
                newMessage.className = 'message-item';
                newMessage.innerHTML = `
                    <div class="message-header">
                        <div class="message-author">${msg.name}</div>
                        <div class="message-date">${msg.date}</div>
                    </div>
                    <div class="message-content">${msg.content}</div>
                `;
                messageList.appendChild(newMessage);
            });
        }
        
        // 初始加载留言
        loadMessages();
        
        messageForm.addEventListener('submit', (e) => {
            e.preventDefault();
            
            const name = document.getElementById('name').value;
            const message = document.getElementById('message-text').value;
            
            if (name && message) {
                // 获取现有留言
                const messages = JSON.parse(localStorage.getItem('messages')) || [];
                
                // 添加新留言
                messages.unshift({
                    name: name,
                    content: message,
                    date: new Date().toLocaleDateString('zh-CN')
                });
                
                // 保存到本地存储
                localStorage.setItem('messages', JSON.stringify(messages));
                
                // 重新加载留言
                loadMessages();
                
                // 清空表单
                messageForm.reset();
                
                // 显示成功提示
                messageSuccess.style.display = 'block';
                
                // 3秒后隐藏成功提示
                setTimeout(() => {
                    messageSuccess.style.display = 'none';
                }, 3000);
            }
        });
        
        // 导航栏滚动效果
        window.addEventListener('scroll', () => {
            const navbar = document.querySelector('.navbar');
            if (window.scrollY > 50) {
                navbar.style.boxShadow = '0 2px 15px rgba(0, 0, 0, 0.15)';
            } else {
                navbar.style.boxShadow = '0 2px 10px rgba(0, 0, 0, 0.08)';
            }
        });
        
        // 修复页面显示问题：确保所有页面都有内容
        document.addEventListener('DOMContentLoaded', function() {
            // 确保首页正确显示
            if (!window.location.hash || window.location.hash === '#home') {
                navigateToPage('home');
            }
        });
        
        // Cusdis评论系统脚本
        setTimeout(() => {
            const script = document.createElement('script');
            script.src = 'https://cusdis.com/js/cusdis.es.js';
            script.async = true;
            script.defer = true;
            document.head.appendChild(script);
        }, 1000);
    </script>
</body>
</html>
