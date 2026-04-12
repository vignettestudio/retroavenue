
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vignette Studio</title>
<style>
    body { font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif; max-width: 800px; margin: 0 auto; padding: 20px; line-height: 1.6; color: #333; text-align: center; }
    h1 { margin-top: 10px; margin-bottom: 10px; color: #222; }
    .slogan { color: #666; font-style: italic; margin-bottom: 30px; }
    
    .scroll-container {
        position: relative;
        margin-bottom: 40px;
        overflow: hidden;
    }

    .scroll-container::before,
    .scroll-container::after {
        content: "";
        position: absolute;
        top: 0;
        width: 40px;
        height: 100%;
        z-index: 2;
        pointer-events: none;
    }
    .scroll-container::before {
        left: 0;
        background: linear-gradient(to right, rgba(255,255,255,1), rgba(255,255,255,0));
    }
    .scroll-container::after {
        right: 0;
        background: linear-gradient(to left, rgba(255,255,255,1), rgba(255,255,255,0));
    }

    .btn-group { 
        display: flex; 
        overflow-x: auto; 
        white-space: nowrap; 
        gap: 10px; 
        padding: 10px 20px;
        -webkit-overflow-scrolling: touch; 
    }
    
    @media (min-width: 650px) {
        .btn-group { justify-content: center; }
        .scroll-container::before, .scroll-container::after { display: none; }
    }
    
    .btn-group::-webkit-scrollbar { display: none; }
    
    .btn { 
        display: inline-block; 
        padding: 8px 16px; 
        border: 1px solid #ddd; 
        border-radius: 20px; 
        cursor: pointer; 
        background-color: #f9f9f9; 
        color: #555; 
        font-weight: bold; 
        text-decoration: none; 
        transition: 0.2s; 
        flex-shrink: 0; 
    }
    .btn:hover { background-color: #eee; }
    .btn.active { background-color: #007bff !important; color: white !important; border-color: #007bff !important; }
    
    .game-img { max-width: 100%; height: auto; max-height: 600px; border-radius: 15px; box-shadow: 0 4px 15px rgba(0,0,0,0.1); margin: 20px 0; }
    .content-section { display: none; text-align: left; }
    .game-header { border-bottom: 2px solid #eee; padding-bottom: 10px; margin-top: 40px; display: flex; align-items: center; gap: 15px; flex-wrap: wrap; }
    .footer-links { margin-top: 50px; padding-top: 20px; border-top: 1px solid #eee; font-size: 0.9em; text-align: center; }
    a { color: #007bff; text-decoration: none; }
</style>
<script>
    function showLang(langId) {
        var contents = document.getElementsByClassName('content-section');
        for (var i = 0; i < contents.length; i++) { contents[i].style.display = 'none'; }
        var buttons = document.getElementsByClassName('btn');
        for (var i = 0; i < buttons.length; i++) { buttons[i].classList.remove('active'); }
        var targetContent = document.getElementById(langId);
        var targetButton = document.getElementById('btn-' + langId);
        if (targetContent) targetContent.style.display = 'block';
        if (targetButton) targetButton.classList.add('active');
    }
    window.onload = function() { showLang('en'); };
</script>
</head>
<body>

<div class="scroll-container">
    <div class="btn-group">
        <a id="btn-en" class="btn active" onclick="showLang('en')">English</a>
        <a id="btn-ko" class="btn" onclick="showLang('ko')">한국어</a>
        <a id="btn-ja" class="btn" onclick="showLang('ja')">日本語</a>
        <a id="btn-tw" class="btn" onclick="showLang('tw')">繁體中文</a>
        <a id="btn-cn" class="btn" onclick="showLang('cn')">简体中文</a>
        <a id="btn-es" class="btn" onclick="showLang('es')">Español</a>
    </div>
</div>

<div id="en" class="content-section">
    <div style="text-align: center;"><h1>Welcome to Vignette Studio</h1><p class="slogan">"Small scenes make memorable stories."</p><img src="intrologo.png" class="game-img" alt="Vignette Studio"></div>
    
    <h2 class="game-header">Block Bomb <a href="https://play.google.com/store/apps/details?id=com.vignettestudio.blockbomb&hl=en" target="_blank"><img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" alt="Get it on Google Play" width="150"></a></h2>
    <p>Strategic explosions on a chessboard! Place blocks and challenge your high score.</p>

    <h2 class="game-header">1OX Quiz Show <a href="https://play.google.com/store/apps/details?id=com.vignettestudio.1ox&hl=en" target="_blank"><img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" alt="Get it on Google Play" width="150"></a></h2>
    <p>Look at themed quizzes or images and choose O or X within a 10-second limit!</p>

    <h2 class="game-header">Coin Arcade <a href="https://play.google.com/store/apps/details?id=com.vignettestudio.coinarcade&hl=en" target="_blank"><img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" alt="Get it on Google Play" width="150"></a></h2>
    <p>Thrilling tactile feedback and satisfying hits! Enjoy a collection of various sports mini-games in an arcade style.</p>

    <div class="footer-links">Contact: vignettemanager@gmail.com | <a href="PRIVACY.html?lang=en">Privacy Policy</a></div>
</div>

<div id="ko" class="content-section">
    <div style="text-align: center;"><h1>Vignette Studio에 오신 것을 환영합니다</h1><p class="slogan">"작은 장면 하나하나가 모여 기억에 남는 이야기를 만듭니다."</p><img src="intrologo.png" class="game-img" alt="Vignette Studio"></div>
    
    <h2 class="game-header">블록밤 (Block Bomb) <a href="https://play.google.com/store/apps/details?id=com.vignettestudio.blockbomb&hl=ko" target="_blank"><img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" alt="Google Play에서 다운로드" width="150"></a></h2>
    <p>체스보드 위에서 펼쳐지는 전략적인 폭발! 블록을 배치하고 최고 점수에 도전하세요.</p>

    <h2 class="game-header">1OX Quiz Show <a href="https://play.google.com/store/apps/details?id=com.vignettestudio.1ox&hl=ko" target="_blank"><img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" alt="Google Play에서 다운로드" width="150"></a></h2>
    <p>10초 안에 각 테마별 퀴즈나 이미지를 보고 O, X를 선택해 정답을 맞혀보세요!</p>

    <h2 class="game-header">코인 아케이드 (Coin Arcade) <a href="https://play.google.com/store/apps/details?id=com.vignettestudio.coinarcade&hl=ko" target="_blank"><img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" alt="Google Play에서 다운로드" width="150"></a></h2>
    <p>짜릿한 손맛과 타격감! 아케이드 스타일로 즐기는 다양한 스포츠 미니 게임 컬렉션.</p>

    <div class="footer-links">이메일: vignettemanager@gmail.com | <a href="PRIVACY.html?lang=ko">개인정보 처리방침</a></div>
</div>

<div id="ja" class="content-section">
    <div style="text-align: center;"><h1>Vignette Studioへようこそ</h1><p class="slogan">「小さなシーンが積み重なり、記憶に残る物語を作ります」</p><img src="intrologo.png" class="game-img" alt="Vignette Studio"></div>
    
    <h2 class="game-header">Block Bomb (ブロックボム) <a href="https://play.google.com/store/apps/details?id=com.vignettestudio.blockbomb&hl=ja" target="_blank"><img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" alt="Google Playで手に入れよう" width="150"></a></h2>
    <p>チェス盤の上で繰り広げられる戦略的爆発！ハイスコアを目指しましょう。</p>

    <h2 class="game-header">1OX Quiz Show <a href="https://play.google.com/store/apps/details?id=com.vignettestudio.1ox&hl=ja" target="_blank"><img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" alt="Google Playで手に入れよう" width="150"></a></h2>
    <p>10秒以内にテーマ別のクイズや画像を見て、OかXを選んで正解を当てましょう！</p>

    <h2 class="game-header">Coin Arcade (コインアーケード) <a href="https://play.google.com/store/apps/details?id=com.vignettestudio.coinarcade&hl=ja" target="_blank"><img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" alt="Google Playで手に入れよう" width="150"></a></h2>
    <p>爽快な手応えと打撃感！アーケードスタイルで楽しむ多彩なスポーツミニゲームコレクション。</p>

    <div class="footer-links">メール: vignettemanager@gmail.com | <a href="PRIVACY.html?lang=ja">プライバシーポリシー</a></div>
</div>

<div id="tw" class="content-section">
    <div style="text-align: center;"><h1>歡迎來到 Vignette Studio</h1><p class="slogan">「每一個小場景，匯聚成難忘的故事。」</p><img src="intrologo.png" class="game-img" alt="Vignette Studio"></div>
    
    <h2 class="game-header">Block Bomb (方塊炸彈) <a href="https://play.google.com/store/apps/details?id=com.vignettestudio.blockbomb&hl=zh_TW" target="_blank"><img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" alt="在Google Play取得" width="150"></a></h2>
    <p>棋盤上的策略爆炸！放置方塊並挑戰最高分。</p>

    <h2 class="game-header">1OX Quiz Show <a href="https://play.google.com/store/apps/details?id=com.vignettestudio.1ox&hl=zh_TW" target="_blank"><img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" alt="在Google Play取得" width="150"></a></h2>
    <p>在10秒內觀看各主題測驗或圖片，選擇 O 或 X 來猜出正確答案！</p>

    <h2 class="game-header">Coin Arcade (金幣街機) <a href="https://play.google.com/store/apps/details?id=com.vignettestudio.coinarcade&hl=zh_TW" target="_blank"><img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" alt="在Google Play取得" width="150"></a></h2>
    <p>刺激的手感與打擊感！以街機風格享受各種體育迷你遊戲合集。</p>

    <div class="footer-links">郵箱: vignettemanager@gmail.com | <a href="PRIVACY.html?lang=tw">隱私政策</a></div>
</div>

<div id="cn" class="content-section">
    <div style="text-align: center;"><h1>欢迎来到 Vignette Studio</h1><p class="slogan">“每一个小场景，汇聚成难忘的故事。”</p><img src="intrologo.png" class="game-img" alt="Vignette Studio"></div>
    
    <h2 class="game-header">Block Bomb (方块炸弹) <a href="https://play.google.com/store/apps/details?id=com.vignettestudio.blockbomb&hl=zh_CN" target="_blank"><img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" alt="在Google Play下载" width="150"></a></h2>
    <p>棋盘上的策略爆炸！放置方块并挑战最高分。</p>

    <h2 class="game-header">1OX Quiz Show <a href="https://play.google.com/store/apps/details?id=com.vignettestudio.1ox&hl=zh_CN" target="_blank"><img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" alt="在Google Play下载" width="150"></a></h2>
    <p>在10秒内观看各主题测验或图片，选择 O 或 X 来猜出正确答案！</p>

    <h2 class="game-header">Coin Arcade (金币街机) <a href="https://play.google.com/store/apps/details?id=com.vignettestudio.coinarcade&hl=zh_CN" target="_blank"><img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" alt="在Google Play下载" width="150"></a></h2>
    <p>刺激的手感与打击感！以街机风格享受各种体育迷你游戏合集。</p>

    <div class="footer-links">邮箱: vignettemanager@gmail.com | <a href="PRIVACY.html?lang=cn">隐私政策</a></div>
</div>

<div id="es" class="content-section">
    <div style="text-align: center;"><h1>Bienvenido a Vignette Studio</h1><p class="slogan">"Las pequeñas escenas crean historias memorables."</p><img src="intrologo.png" class="game-img" alt="Vignette Studio"></div>
    
    <h2 class="game-header">Block Bomb <a href="https://play.google.com/store/apps/details?id=com.vignettestudio.blockbomb&hl=es" target="_blank"><img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" alt="Disponible en Google Play" width="150"></a></h2>
    <p>¡Explosiones estratégicas en un tablero de ajedrez! Desafía tu puntuación más alta.</p>

    <h2 class="game-header">1OX Quiz Show <a href="https://play.google.com/store/apps/details?id=com.vignettestudio.1ox&hl=es" target="_blank"><img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" alt="Disponible en Google Play" width="150"></a></h2>
    <p>¡Mira cuestionarios o imágenes temáticas y elige O o X en un límite de 10 segundos!</p>

    <h2 class="game-header">Coin Arcade <a href="https://play.google.com/store/apps/details?id=com.vignettestudio.coinarcade&hl=es" target="_blank"><img src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg" alt="Disponible en Google Play" width="150"></a></h2>
    <p>¡Retroalimentación táctil y golpes satisfactorios! Disfruta de una colección de varios minijuegos de deportes con estilo arcade.</p>

    <div class="footer-links">Email: vignettemanager@gmail.com | <a href="PRIVACY.html?lang=es">Política de privacidad</a></div>
</div>

</body>
</html>
