
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Privacy Policy - Vignette Studio</title>
<style>
    body { font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif; max-width: 800px; margin: 0 auto; padding: 20px; line-height: 1.6; color: #333; text-align: left; }
    h1 { border-bottom: 2px solid #eee; margin-top: 0; padding-top: 30px; padding-bottom: 30px; text-align: center; }
    h2 { color: #007bff; margin-top: 30px; font-size: 1.2em; border-left: 5px solid #007bff; padding-left: 10px; }
    
    .scroll-container {
        position: sticky;
        top: 0;
        background: white;
        z-index: 100;
        margin-bottom: 0px;
        border-bottom: 1px solid #eee;
        overflow: hidden; 
    }

    .scroll-container::before,
    .scroll-container::after {
        content: "";
        position: absolute;
        top: 0;
        width: 30px; 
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
        padding: 10px 20px; 
        gap: 5px; 
        -webkit-overflow-scrolling: touch; 
    }
    
    .btn-group::-webkit-scrollbar { display: none; }

    @media (min-width: 650px) {
        .btn-group { justify-content: center; }
        .scroll-container::before, .scroll-container::after { display: none; }
    }

    .btn { 
        display: inline-block; 
        padding: 10px 15px; 
        border: 1px solid #ddd; 
        border-radius: 20px; 
        cursor: pointer; 
        background-color: #f9f9f9; 
        font-weight: bold; 
        text-decoration: none; 
        color: #555; 
        transition: 0.2s; 
        font-size: 0.85em; 
        flex-shrink: 0; 
    }
    .btn.active { background-color: #007bff !important; color: white !important; border-color: #007bff !important; }
    
    .content-section { display: none; } 
    .footer-home { margin-top: 50px; text-align: center; padding: 20px; border-top: 1px solid #eee; }
    a { color: #007bff; text-decoration: none; }
    ul { padding-left: 20px; }
    li { margin-bottom: 8px; }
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
    window.onload = function() {
        const urlParams = new URLSearchParams(window.location.search);
        const lang = urlParams.get('lang') || 'en';
        showLang(lang);
    };
</script>
</head>
<body>

<div class="scroll-container">
    <div class="btn-group">
        <a id="btn-en" class="btn" onclick="showLang('en')">English</a>
        <a id="btn-ko" class="btn" onclick="showLang('ko')">한국어</a>
        <a id="btn-ja" class="btn" onclick="showLang('ja')">日本語</a>
        <a id="btn-tw" class="btn" onclick="showLang('tw')">繁體中文</a>
        <a id="btn-cn" class="btn" onclick="showLang('cn')">简体中文</a>
        <a id="btn-es" class="btn" onclick="showLang('es')">Español</a>
    </div>
</div>

<div id="ko" class="content-section">
    <h1>개인정보 처리방침 (Vignette Studio)</h1>
    <p><strong>시행일:</strong> 2026년 4월 12일</p>
    <h2>1. 수집 항목 및 방법</h2>
    <ul>
        <li><strong>계정 정보:</strong> 게임 데이터 연동을 위한 Google 또는 Apple 로그인(식별 ID, 닉네임) 및 게스트 기기 ID.</li>
        <li><strong>광고 및 통계:</strong> 맞춤형 광고 제공을 위한 기기 광고 식별자(Android ADID / iOS IDFA) 및 서비스 이용 기록.</li>
    </ul>
    <h2>2. 이용 목적 및 결제 정책</h2>
    <p>게임 데이터 클라우드 저장 및 복구, 글로벌 랭킹 시스템 운영, 맞춤형 광고 송출 및 서비스 통계 분석을 위해 정보를 이용합니다.<br>
    <strong>※ 본 앱은 인앱 결제(유료 아이템 구매)를 제공하지 않으며, 사용자의 금융 정보를 절대 수집하지 않습니다.</strong></p>
    <h2>3. 제3자 서비스 제공 및 위탁</h2>
    <ul>
        <li>Google Services (Play, AdMob): <a href="https://policies.google.com/privacy" target="_blank">개인정보 처리방침</a></li>
        <li>Apple (Sign-in): <a href="https://www.apple.com/legal/privacy/" target="_blank">개인정보 처리방침</a></li>
        <li>Unity Ads / Analytics: <a href="https://unity3d.com/legal/privacy-policy" target="_blank">개인정보 처리방침</a></li>
    </ul>
    <h2>4. 개인정보의 보유, 파기 및 계정 삭제</h2>
    <p>사용자는 언제든지 앱 내 <strong>'설정 > 계정 탈퇴(삭제)'</strong> 메뉴를 이용하거나 이메일로 데이터 삭제를 요청할 수 있습니다. 계정 삭제 요청 시 서버에 저장된 모든 식별 정보와 게임 데이터는 즉시 영구 파기됩니다.</p>
    <h2>5. 아동 보호 정책</h2>
    <p>당사는 만 13세 미만 아동의 개인정보를 고의로 수집하지 않습니다.</p>
    <h2>6. 문의처</h2>
    <p>Email: vignettemanager@gmail.com</p>
</div>

<div id="en" class="content-section">
    <h1>Privacy Policy (Vignette Studio)</h1>
    <p><strong>Effective Date:</strong> April 12, 2026</p>
    <h2>1. Information We Collect</h2>
    <ul>
        <li><strong>Account Info:</strong> Google or Apple Sign-In (Identifier, Nickname) or Guest Device ID for cloud saves.</li>
        <li><strong>Ads & Analytics:</strong> Advertising Identifiers (Android ADID / iOS IDFA) and usage logs for personalized ads.</li>
    </ul>
    <h2>2. Purpose of Use & Payment Policy</h2>
    <p>Game data restoration, Leaderboards, Serving personalized ads, and Statistical analysis.<br>
    <strong>※ Our apps do not offer In-App Purchases. We do not collect or process any financial information.</strong></p>
    <h2>3. Third-Party Services</h2>
    <ul>
        <li>Google Services (Play, AdMob): <a href="https://policies.google.com/privacy" target="_blank">Privacy Policy</a></li>
        <li>Apple (Sign-in): <a href="https://www.apple.com/legal/privacy/" target="_blank">Privacy Policy</a></li>
        <li>Unity Ads / Analytics: <a href="https://unity3d.com/legal/privacy-policy" target="_blank">Privacy Policy</a></li>
    </ul>
    <h2>4. Data Deletion and Account Removal</h2>
    <p>Users can delete their account and associated data at any time by using the <strong>'Delete Account'</strong> button within the in-app Settings menu, or by emailing us. Upon request, all identifiable information and game data will be permanently deleted from our servers.</p>
    <h2>5. Children's Privacy</h2>
    <p>We do not knowingly collect personal information from children under 13.</p>
    <h2>6. Contact Us</h2>
    <p>Email: vignettemanager@gmail.com</p>
</div>

<div id="ja" class="content-section">
    <h1>プライバシーポリシー (Vignette Studio)</h1>
    <p><strong>発効日:</strong> 2026年4月12日</p>
    <h2>1. 収集する情報</h2>
    <ul>
        <li><strong>アカウント情報:</strong> GoogleまたはAppleログイン（識別ID、ニックネーム）、ゲストID。</li>
        <li><strong>広告および統計:</strong> カスタマイズ広告のための広告識別子（Android ADID / iOS IDFA）および利用記録。</li>
    </ul>
    <h2>2. 利用目的と決済ポリシー</h2>
    <p>ゲームデータのクラウド保存と復元、ランキング、パーソナライズされた広告配信、統計分析。<br>
    <strong>※ 当アプリではアプリ内課金を提供しておらず、クレジットカードなどの金融情報は一切収集しません。</strong></p>
    <h2>3. 第三者サービス</h2>
    <ul>
        <li>Google Services (Play, AdMob): <a href="https://policies.google.com/privacy" target="_blank">プライバシーポリシー</a></li>
        <li>Apple (Sign-in): <a href="https://www.apple.com/legal/privacy/" target="_blank">プライバシーポリシー</a></li>
        <li>Unity Ads / Analytics: <a href="https://unity3d.com/legal/privacy-policy" target="_blank">プライバシーポリシー</a></li>
    </ul>
    <h2>4. データの削除とアカウント退会</h2>
    <p>ユーザーは、アプリ内の<strong>「設定 > アカウント削除」</strong>メニュー、またはメールを通じていつでもデータ削除をリクエストできます。依頼後、すべてのデータはサーバーから永久に削除されます。</p>
    <h2>5. 児童保護</h2>
    <p>13歳未満の児童の個人情報は収集しません。</p>
    <h2>6. お問い合わせ</h2>
    <p>Email: vignettemanager@gmail.com</p>
</div>

<div id="tw" class="content-section">
    <h1>隱私權政策 (Vignette Studio)</h1>
    <p><strong>生效日期:</strong> 2026年4月12日</p>
    <h2>1. 收集項目</h2>
    <ul>
        <li><strong>帳號資訊:</strong> Google 或 Apple 登入（唯一 ID、暱稱）或賓客 ID，用於雲端存檔。</li>
        <li><strong>廣告與分析:</strong> 用於個性化廣告的廣告識別碼（Android ADID / iOS IDFA）及服務利用紀錄。</li>
    </ul>
    <h2>2. 利用目的與付款政策</h2>
    <p>遊戲數據雲端儲存與復原、排行榜、投放個性化廣告、統計分析。<br>
    <strong>※ 本應用程式不提供應用內購買（In-App Purchases），絕不收集任何金融資訊。</strong></p>
    <h2>3. 第三方服務</h2>
    <ul>
        <li>Google Services (Play, AdMob): <a href="https://policies.google.com/privacy" target="_blank">隱私權政策</a></li>
        <li>Apple (Sign-in): <a href="https://www.apple.com/legal/privacy/" target="_blank">隱私權政策</a></li>
        <li>Unity Ads / Analytics: <a href="https://unity3d.com/legal/privacy-policy" target="_blank">隱私權政策</a></li>
    </ul>
    <h2>4. 數據刪除與帳號註銷</h2>
    <p>用戶可隨時透過應用程式內<strong>「設定 > 刪除帳號」</strong>或發送郵件申請刪除數據。收到申請後，所有伺服器上的相關數據將被永久刪除。</p>
    <h2>5. 兒童保護</h2>
    <p>我們不會有意收集 13 歲以下兒童的個人資訊。</p>
    <h2>6. 聯繫我們</h2>
    <p>Email: vignettemanager@gmail.com</p>
</div>

<div id="cn" class="content-section">
    <h1>隐私政策 (Vignette Studio)</h1>
    <p><strong>生效日期:</strong> 2026年4月12日</p>
    <h2>1. 收集项目</h2>
    <ul>
        <li><strong>账号信息:</strong> Google 或 Apple 登录（唯一 ID、昵称）或游客 ID，用于云端存档。</li>
        <li><strong>广告与分析:</strong> 用于个性化广告的广告识别码（Android ADID / iOS IDFA）及服务利用纪录。</li>
    </ul>
    <h2>2. 利用目的与付款政策</h2>
    <p>游戏数据云端储存与复原、排行榜、投放个性化广告、统计分析。<br>
    <strong>※ 本应用程序不提供应用内购买（In-App Purchases），绝不收集任何金融信息。</strong></p>
    <h2>3. 第三方服务</h2>
    <ul>
        <li>Google Services (Play, AdMob): <a href="https://policies.google.com/privacy" target="_blank">隐私权政策</a></li>
        <li>Apple (Sign-in): <a href="https://www.apple.com/legal/privacy/" target="_blank">隐私权政策</a></li>
        <li>Unity Ads / Analytics: <a href="https://unity3d.com/legal/privacy-policy" target="_blank">隐私权政策</a></li>
    </ul>
    <h2>4. 数据删除与账号注销</h2>
    <p>用户可随时通过应用程序内<strong>“设置 > 删除账号”</strong>或发送邮件申请删除数据。收到申请后，所有服务器上的相关数据将被永久删除。</p>
    <h2>5. 儿童保护</h2>
    <p>我们不会有意收集 13 岁以下儿童的个人信息。</p>
    <h2>6. 联系我们</h2>
    <p>Email: vignettemanager@gmail.com</p>
</div>

<div id="es" class="content-section">
    <h1>Política de Privacidad (Vignette Studio)</h1>
    <p><strong>Fecha de vigencia:</strong> 12 de abril de 2026</p>
    <h2>1. Información recopilada</h2>
    <ul>
        <li><strong>Información de la cuenta:</strong> Inicio de sesión de Google o Apple (ID, apodo) o ID de invitado para guardado en la nube.</li>
        <li><strong>Anuncios y análisis:</strong> Identificadores de anuncios (Android ADID / iOS IDFA) y datos de uso para anuncios personalizados.</li>
    </ul>
    <h2>2. Propósito de uso y Política de pagos</h2>
    <p>Restauración de datos en la nube, Clasificación global, Publicidad personalizada, Análisis estadístico.<br>
    <strong>※ Nuestra aplicación no ofrece compras dentro de la aplicación. No recopilamos ninguna información financiera.</strong></p>
    <h2>3. Servicios de terceros</h2>
    <ul>
        <li>Google Services (Play, AdMob): <a href="https://policies.google.com/privacy" target="_blank">Política de privacidad</a></li>
        <li>Apple (Sign-in): <a href="https://www.apple.com/legal/privacy/" target="_blank">Política de privacidad</a></li>
        <li>Unity Ads / Analytics: <a href="https://unity3d.com/legal/privacy-policy" target="_blank">Política de privacidad</a></li>
    </ul>
    <h2>4. Eliminación de datos y cuenta</h2>
    <p>Los usuarios pueden eliminar su cuenta y datos asociados en cualquier momento desde <strong>"Configuración > Eliminar cuenta"</strong> en la aplicación o enviándonos un correo electrónico. Todos los datos serán eliminados permanentemente de nuestros servidores tras la solicitud.</p>
    <h2>5. Protección de menores</h2>
    <p>No recopilamos intencionalmente información personal de menores de 13 años.</p>
    <h2>6. Contacto</h2>
    <p>Email: vignettemanager@gmail.com</p>
</div>

<div class="footer-home">
    <a href="index.html">← Back to Home / 홈으로 돌아가기</a>
</div>

</body>
</html>
