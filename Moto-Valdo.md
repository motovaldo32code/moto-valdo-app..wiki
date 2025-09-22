
1. index.html

<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset=" UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Moto-Valdo - Conectando motofretistas e clientes">
    <meta name="theme-color" content="#FF6B00">
    <title>Moto-Valdo - Conectando Motofretistas</title>
    <link rel="icon" type="image/png" href="/favicon.png">
    <link rel="apple-touch-icon" href="/apple-touch-icon.png">
    <link rel="manifest" href="/manifest.json">
    <style>
        :root {
            --primary: #FF6B00;
            --secondary: #003366;
            --light: #f8f9fa;
            --dark: #343a40;
            --success: #28a745;
            --warning: #ffc107;
            --danger: #dc3545;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f5f5f5;
            color: #333;
        }
        
        .container {
            max-width: 100%;
            padding: 0 15px;
            margin: 0 auto;
        }
        
        header {
            background-color: var(--primary);
            color: white;
            padding: 15px 0;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
            font-weight: bold;
            font-size: 1.5rem;
        }
        
        .logo-img {
            width: 40px;
            height: 40px;
            margin-right: 10px;
            object-fit: contain;
        }
        
        .nav-toggle {
            background: none;
            border: none;
            color: white;
            font-size: 1.5rem;
            cursor: pointer;
        }
        
        .main-nav {
            position: fixed;
            top: 0;
            right: -250px;
            width: 250px;
            height: 100vh;
            background-color: white;
            box-shadow: -2px 0 5px rgba(0,0,0,0.1);
            transition: right 0.3s ease;
            z-index: 1000;
            padding: 20px;
        }
        
        .main-nav.open {
            right: 0;
        }
        
        .nav-close {
            position: absolute;
            top: 15px;
            right: 15px;
            background: none;
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
        }
        
        .nav-list {
            list-style: none;
            margin-top: 40px;
        }
        
        .nav-item {
            margin-bottom: 15px;
        }
        
        .nav-link {
            color: var(--dark);
            text-decoration: none;
            font-weight: 500;
            display: block;
            padding: 10px 0;
            border-bottom: 1px solid #eee;
        }
        
        .overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.5);
            display: none;
            z-index: 999;
        }
        
        .overlay.open {
            display: block;
        }
        
        .page {
            display: none;
            padding: 20px 0;
            animation: fadeIn 0.3s ease;
        }
        
        .page.active {
            display: block;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        .card {
            background-color: white;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            padding: 20px;
            margin-bottom: 20px;
        }
        
        .btn {
            display: inline-block;
            padding: 10px 20px;
            background-color: var(--primary);
            color: white;
            border: none;
            border-radius: 5px;
            font-weight: 500;
            cursor: pointer;
            text-align: center;
            text-decoration: none;
        }
        
        .btn-block {
            display: block;
            width: 100%;
        }
        
        .btn-secondary {
            background-color: var(--secondary);
        }
        
        .status-badge {
            display: inline-block;
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: 500;
        }
        
        .status-online {
            background-color: var(--success);
            color: white;
        }
        
        .status-offline {
            background-color: #6c757d;
            color: white;
        }
        
        .delivery-card {
            border-left: 4px solid var(--primary);
        }
        
        .delivery-info {
            margin-bottom: 15px;
        }
        
        .delivery-route {
            display: flex;
            align-items: center;
            margin-bottom: 10px;
        }
        
        .route-dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            margin-right: 10px;
        }
        
        .dot-start {
            background-color: var(--success);
        }
        
        .dot-end {
            background-color: var(--danger);
        }
        
        .route-line {
            width: 2px;
            height: 20px;
            background-color: #ddd;
            margin-left: 5px;
            margin-right: 10px;
        }
        
        .value-display {
            font-size: 1.5rem;
            font-weight: bold;
            color: var(--primary);
            text-align: center;
            margin: 15px 0;
        }
        
        .tab-container {
            display: flex;
            border-bottom: 1px solid #ddd;
            margin-bottom: 20px;
        }
        
        .tab {
            padding: 10px 20px;
            cursor: pointer;
            border-bottom: 3px solid transparent;
        }
        
        .tab.active {
            border-bottom-color: var(--primary);
            color: var(--primary);
            font-weight: 500;
        }
        
        .tab-content {
            display: none;
        }
        
        .tab-content.active {
            display: block;
        }
        
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
            margin-bottom: 20px;
        }
        
        .stat-card {
            background-color: white;
            border-radius: 10px;
            padding: 15px;
            text-align: center;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        
        .stat-value {
            font-size: 1.8rem;
            font-weight: bold;
            color: var(--primary);
            margin: 10px 0;
        }
        
        .stat-label {
            color: #6c757d;
            font-size: 0.9rem;
        }
        
        .map-placeholder {
            height: 200px;
            background-color: #eee;
            border-radius: 10px;
            display: flex;
            justify-content: center;
            align-items: center;
            color: #6c757d;
            margin-bottom: 20px;
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        .form-label {
            display: block;
            margin-bottom: 5px;
            font-weight: 500;
        }
        
        .form-input {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 1rem;
        }
        
        .rating {
            display: flex;
            margin: 10px 0;
        }
        
        .rating-star {
            color: #ddd;
            font-size: 1.5rem;
            margin-right: 5px;
        }
        
        .rating-star.active {
            color: var(--warning);
        }
        
        footer {
            background-color: var(--secondary);
            color: white;
            padding: 20px 0;
            text-align: center;
            margin-top: 40px;
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <img src="/logo.png" alt="Moto-Valdo Logo" class="logo-img">
                    <span>Moto-Valdo</span>
                </div>
                <button class="nav-toggle">☰</button>
            </div>
        </div>
    </header>

    <nav class="main-nav">
        <button class="nav-close">×</button>
        <ul class="nav-list">
            <li class="nav-item"><a href="#" class="nav-link" data-page="dashboard">Início</a></li>
            <li class="nav-item"><a href="#" class="nav-link" data-page="deliveries">Entregas</a></li>
            <li class="nav-item"><a href="#" class="nav-link" data-page="earnings">Ganhos</a></li>
            <li class="nav-item"><a href="#" class="nav-link" data-page="profile">Meu Perfil</a></li>
            <li class="nav-item"><a href="#" class="nav-link" data-page="support">Suporte</a></li>
            <li class="nav-item"><a href="#" class="nav-link" id="logout">Sair</a></li>
        </ul>
    </nav>

    <div class="overlay"></div>

    <main class="container">
        <section id="login" class="page active">
            <div style="max-width: 400px; margin: 50px auto;">
                <div class="card">
                    <h2 style="text-align: center; margin-bottom: 20px;">Acesse sua conta</h2>
                    <div class="form-group">
                        <label class="form-label">E-mail</label>
                        <input type="email" class="form-input" placeholder="Seu e-mail">
                    </div>
                    <div class="form-group">
                        <label class="form-label">Senha</label>
                        <input type="password" class="form-input" placeholder="Sua senha">
                    </div>
                    <button class="btn btn-block" id="login-btn">Entrar</button>
                    <p style="text-align: center; margin-top: 20px;">
                        Não tem conta? <a href="#" id="show-register">Cadastre-se</a>
                    </p>
                </div>
            </div>
        </section>

        <section id="register" class="page">
            <div style="max-width: 400px; margin: 30px auto;">
                <div class="card">
                    <h2 style="text-align: center; margin-bottom: 20px;">Criar conta</h2>
                    <div class="form-group">
                        <label class="form-label">Nome completo</label>
                        <input type="text" class="form-input" placeholder="Seu nome">
                    </div>
                    <div class="form-group">
                        <label class="form-label">E-mail</label>
                        <input type="email" class="form-input" placeholder="Seu e-mail">
                    </div>
                    <div class="form-group">
                        <label class="form-label">Telefone</label>
                        <input type="tel" class="form-input" placeholder="Seu telefone">
                    </div>
                    <div class="form-group">
                        <label class="form-label">Senha</label>
                        <input type="password" class="form-input" placeholder="Crie uma senha">
                    </div>
                    <div class="form-group">
                        <label class="form-label">Placa da moto</label>
                        <input type="text" class="form-input" placeholder="ABC-1234">
                    </div>
                    <button class="btn btn-block" id="register-btn">Cadastrar</button>
                    <p style="text-align: center; margin-top: 20px;">
                        Já tem conta? <a href="#" id="show-login">Fazer login</a>
                    </p>
                </div>
            </div>
        </section>

        <section id="dashboard" class="page">
            <h2 style="margin-bottom: 20px;">Olá, Valdo!</h2>
            
            <div class="card">
                <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px;">
                    <h3>Status</h3>
                    <span class="status-badge status-online">Online</span>
                </div>
                <p>Você está disponível para receber solicitações de entrega.</p>
                <button class="btn btn-block" style="margin-top: 15px;" id="toggle-status">Ficar Offline</button>
            </div>
            
            <div class="stats-grid">
                <div class="stat-card">
                    <div class="stat-label">Entregas Hoje</div>
                    <div class="stat-value">5</div>
                </div>
                <div class="stat-card">
                    <div class="stat-label">Ganhos Hoje</div>
                    <div class="stat-value" id="today-earnings">R$ 25,00</div>
                </div>
            </div>
            
            <h3 style="margin-bottom: 15px;">Solicitações Disponíveis</h3>
            
            <div class="card delivery-card">
                <div class="delivery-info">
                    <div class="delivery-route">
                        <span class="route-dot dot-start"></span>
                        <div>
                            <div><strong>Retirada:</strong> Padaria Sabor da Vovó</div>
                            <div style="font-size: 0.9rem; color: #6c757d;">Rua Piauí, 123 - Monte Alegre</div>
                        </div>
                    </div>
                    <div class="route-line"></div>
                    <div class="delivery-route">
                        <span class="route-dot dot-end"></span>
                        <div>
                            <div><strong>Entrega:</strong> Cliente - Maria Santos</div>
                            <div style="font-size: 0.9rem; color: #6c757d;">Rua do Comércio, 456 - Monte Alegre</div>
                        </div>
                    </div>
                </div>
                <div style="display: flex; justify-content: space-between; margin-bottom: 15px;">
                    <div>
                        <div>Distância: 1.5km</div>
                        <div>Tempo estimado: 5min</div>
                    </div>
                    <div class="value-display">R$ 5,00</div>
                </div>
                <button class="btn btn-block">Aceitar Entrega</button>
            </div>
            
            <div class="card delivery-card">
                <div class="delivery-info">
                    <div class="delivery-route">
                        <span class="route-dot dot-start"></span>
                        <div>
                            <div><strong>Retirada:</strong> Farmácia Popular</div>
                            <div style="font-size: 0.9rem; color: #6c757d;">Av. Monte Alegre, 789</div>
                        </div>
                    </div>
                    <div class="route-line"></div>
                    <div class="delivery-route">
                        <span class="route-dot dot-end"></span>
                        <div>
                            <div><strong>Entrega:</strong> Cliente - João Oliveira</div>
                            <div style="font-size: 0.9rem; color: #6c757d;">Travessa Sete de Setembro, 1011 - Monte Alegre</div>
                        </div>
                    </div>
                </div>
                <div style="display: flex; justify-content: space-between; margin-bottom: 15px;">
                    <div>
                        <div>Distância: 2.1km</div>
                        <div>Tempo estimado: 8min</div>
                    </div>
                    <div class="value-display">R$ 5,00</div>
                </div>
                <button class="btn btn-block">Aceitar Entrega</button>
            </div>
        </section>

        <section id="deliveries" class="page">
            <h2 style="margin-bottom: 20px;">Minhas Entregas</h2>
            
            <div class="tab-container">
                <div class="tab active" data-tab="current">Em Andamento</div>
                <div class="tab" data-tab="completed">Concluídas</div>
            </div>
            
            <div class="tab-content active" id="current-tab">
                <div class="card">
                    <h3 style="margin-bottom: 15px;">Entrega em Andamento</h3>
                    <div class="map-placeholder">
                        
                    </div>
                    <div class="delivery-info">
                        <div class="delivery-route">
                            <span class="route-dot dot-start"></span>
                            <div>
                                <div><strong>Retirada:</strong> Loja de Conveniência</div>
                                <div style="font-size: 0.9rem; color: #6c757d;">Av. Doutor Fernando Guilhon, 321 - Monte Alegre</div>
                            </div>
                        </div>
                        <div class="route-line"></div>
                        <div class="delivery-route">
                            <span class="route-dot dot-end"></span>
                            <div>
                                <div><strong>Entrega:</strong> Cliente - Carlos Oliveira</div>
                                <div style="font-size: 0.9rem; color: #6c757d;">Praça da República, 150 - Monte Alegre</div>
                            </div>
                        </div>
                    </div>
                    <div style="display: flex; justify-content: space-between; margin: 15px 0;">
                        <div>
                            <div>Distância: 3.0km</div>
                            <div>Tempo estimado: 10min</div>
                        </div>
                        <div class="value-display">R$ 5,00</div>
                    </div>
                    <button class="btn btn-block">Marcar como Entregue</button>
                </div>
            </div>
            
            <div class="tab-content" id="completed-tab">
                <div class="card">
                    <div style="display: flex; justify-content: space-between; margin-bottom: 10px;">
                        <h3>Entrega Concluída</h3>
                        <div style="color: var(--success); font-weight: 500;">Concluída</div>
                    </div>
                    <div class="delivery-info">
                        <div class="delivery-route">
                            <span class="route-dot dot-start"></span>
                            <div>
                                <div><strong>Retirada:</strong> Supermercado</div>
                                <div style="font-size: 0.9rem; color: #6c757d;">Rua Cândido de Oliveira, 500 - Monte Alegre</div>
                            </div>
                        </div>
                        <div class="route-line"></div>
                        <div class="delivery-route">
                            <span class="route-dot dot-end"></span>
                            <div>
                                <div><strong>Entrega:</strong> Cliente - Ana Costa</div>
                                <div style="font-size: 0.9rem; color: #6c757d;">Av. Principal, 200 - Monte Alegre</div>
                            </div>
                        </div>
                    </div>
                    <div style="display: flex; justify-content: space-between; margin: 15px 0;">
                        <div>
                            <div>Concluída: 20/09/2025 10:30</div>
                        </div>
                        <div class="value-display">R$ 5,00</div>
                    </div>
                    <div>
                        <div class="rating">
                            <span class="rating-star active">★</span>
                            <span class="rating-star active">★</span>
                            <span class="rating-star active">★</span>
                            <span class="rating-star active">★</span>
                            <span class="rating-star active">★</span>
                        </div>
                        <p>"Entrega rápida e cuidadosa. Recomendo!"</p>
                    </div>
                </div>
            </div>
        </section>

        <section id="earnings" class="page">
            <div style="max-width: 400px; margin: 0 auto;">
                <div class="card">
                    <h2 style="text-align: center; margin-bottom: 20px;">Meus Ganhos</h2>
                    <div class="stat-card">
                        <div class="stat-label">Total de Ganhos na Semana</div>
                        <div class="stat-value">R$ 150,00</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-label">Total de Entregas na Semana</div>
                        <div class="stat-value">30</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-label">Ganhos de Hoje</div>
                        <div class="stat-value">R$ 25,00</div>
                    </div>
                    <button class="btn btn-block" style="margin-top: 20px;">Ver Histórico Completo</button>
                </div>
            </div>
        </section>

        <section id="profile" class="page">
            <div style="max-width: 400px; margin: 0 auto;">
                <div class="card">
                    <h2 style="text-align: center; margin-bottom: 20px;">Meu Perfil</h2>
                    <div class="form-group">
                        <label class="form-label">Nome</label>
                        <input type="text" class="form-input" value="Valdo" readonly>
                    </div>
                    <div class="form-group">
                        <label class="form-label">E-mail</label>
                        <input type="email" class="form-input" value="valdo@email.com" readonly>
                    </div>
                    <div class="form-group">
                        <label class="form-label">Telefone</label>
                        <input type="tel" class="form-input" value="(93) 98888-8888" readonly>
                    </div>
                    <div class="form-group">
                        <label class="form-label">Placa da Moto</label>
                        <input type="text" class="form-input" value="ABC-1234" readonly>
                    </div>
                    <div class="stat-card">
                        <div class="stat-label">Classificação</div>
                        <div class="rating" style="justify-content: center;">
                            <span class="rating-star active">★</span>
                            <span class="rating-star active">★</span>
                            <span class="rating-star active">★</span>
                            <span class="rating-star active">★</span>
                            <span class="rating-star">★</span>
                        </div>
                    </div>
                    <button class="btn btn-block" style="margin-top: 20px;">Editar Perfil</button>
                </div>
            </div>
        </section>

        <section id="support" class="page">
            <div style="max-width: 400px; margin: 0 auto;">
                <div class="card">
                    <h2 style="text-align: center; margin-bottom: 20px;">Suporte</h2>
                    <p style="text-align: center; margin-bottom: 20px;">Entre em contato com a nossa equipe de suporte para tirar suas dúvidas ou resolver problemas.</p>
                    <div class="form-group">
                        <label class="form-label">Assunto</label>
                        <input type="text" class="form-input" placeholder="Ex: Problema com uma entrega">
                    </div>
                    <div class="form-group">
                        <label class="form-label">Mensagem</label>
                        <textarea class="form-input" rows="5" placeholder="Descreva seu problema ou dúvida em detalhes."></textarea>
                    </div>
                    <button class="btn btn-block">Enviar Mensagem</button>
                    <div style="text-align: center; margin-top: 20px;">
                        <p>Ou ligue para:</p>
                        <p style="font-weight: bold; font-size: 1.2rem;">(93) 99999-9999</p>
                    </div>
                </div>
            </div>
        </section>
        
    </main>

    <footer>
        <div class="container">
            <p>Moto-Valdo &copy; 2025 - Conectando motofretistas e clientes</p>
        </div>
    </footer>

    <script>
        // Estado da aplicação
        const appState = {
            isLoggedIn: false,
            isOnline: true,
            currentPage: 'login'
        };

        // Inicialização
        document.addEventListener('DOMContentLoaded', () => {
            initializeApp();
            registerServiceWorker();
        });

        function initializeApp() {
            // Navegação entre páginas
            document.querySelectorAll('.nav-link').forEach(link => {
                link.addEventListener('click', function(e) {
                    e.preventDefault();
                    const pageId = this.getAttribute('data-page');
                    if (pageId && appState.isLoggedIn) {
                        showPage(pageId);
                        closeNav();
                    } else if (pageId === 'logout') {
                        logout();
                    }
                });
            });

            // Alternar entre login e registro
            document.getElementById('show-register').addEventListener('click', e => {
                e.preventDefault();
                showPage('register');
            });

            document.getElementById('show-login').addEventListener('click', e => {
                e.preventDefault();
                showPage('login');
            });

            // Login simulado
            document.getElementById('login-btn').addEventListener('click', () => {
                appState.isLoggedIn = true;
                showPage('dashboard');
            });

            // Registro simulado
            document.getElementById('register-btn').addEventListener('click', () => {
                appState.isLoggedIn = true;
                showPage('dashboard');
            });

            // Logout
            document.getElementById('logout').addEventListener('click', e => {
                e.preventDefault();
                logout();
            });

            // Status toggle
            document.getElementById('toggle-status').addEventListener('click', () => {
                appState.isOnline = !appState.isOnline;
                updateStatusDisplay();
            });

            // Menu de navegação
            document.querySelector('.nav-toggle').addEventListener('click', openNav);
            document.querySelector('.nav-close').addEventListener('click', closeNav);
            document.querySelector('.overlay').addEventListener('click', closeNav);

            // Tabs na página de entregas
            document.querySelectorAll('.tab').forEach(tab => {
                tab.addEventListener('click', function() {
                    const tabId = this.getAttribute('data-tab');
                    document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
                    this.classList.add('active');
                    document.querySelectorAll('.tab-content').forEach(content => {
                        content.classList.remove('active');
                    });
                    document.getElementById(${tabId}-tab).classList.add('active');
                });
            });

            // Mostrar página inicial
            showPage(appState.currentPage);
        }

        function showPage(pageId) {
            if (!appState.isLoggedIn && pageId !== 'login' && pageId !== 'register') {
                pageId = 'login';
            }
            
            appState.currentPage = pageId;
            document.querySelectorAll('.page').forEach(page => {
                page.classList.remove('active');
            });
            document.getElementById(pageId).classList.add('active');
        }

        function openNav() {
            if (appState.isLoggedIn) {
                document.querySelector('.main-nav').classList.add('open');
                document.querySelector('.overlay').classList.add('open');
            }
        }

        function closeNav() {
            document.querySelector('.main-nav').classList.remove('open');
            document.querySelector('.overlay').classList.remove('open');
        }

        function logout() {
            appState.isLoggedIn = false;
            appState.isOnline = true;
            showPage('login');
            closeNav();
            updateStatusDisplay();
        }

        function updateStatusDisplay() {
            const statusBadge = document.querySelector('.status-badge');
            const statusButton = document.getElementById('toggle-status');
            if (statusBadge && statusButton) {
                statusBadge.classList.toggle('status-online', appState.isOnline);
                statusBadge.classList.toggle('status-offline', !appState.isOnline);
                statusBadge.textContent = appState.isOnline ? 'Online' : 'Offline';
                statusButton.textContent = appState.isOnline ? 'Ficar Offline' : 'Ficar Online';
            }
        }

        function registerServiceWorker() {
            if ('serviceWorker' in navigator) {
                navigator.serviceWorker.register('/sw.js')
                    .then(reg => console.log('Service Worker registered', reg))
                    .catch(err => console.error('Service Worker registration failed', err));
            }
        }
    </script>
</body>
</html>

2. manifest.json

{
    "name": "Moto-Valdo",
    "short_name": "Moto-Valdo",
    "description": "Conectando motofretistas e clientes",
    "start_url": "/",
    "display": "standalone",
    "background_color": "#FF6B00",
    "theme_color": "#FF6B00",
    "icons": [
        {
            "src": "/icon-192.png",
            "sizes": "192x192",
            "type": "image/png"
        },
        {
            "src": "/icon-512.png",
            "sizes": "512x512",
            "type": "image/png"
        }
    ]
}

3. sw.js

self.addEventListener('install', event => {
    event.waitUntil(
        caches.open('moto-valdo-v1').then(cache => {
            return cache.addAll([
                '/',
                '/index.html',
                '/favicon.png',
                '/logo.png',
                '/icon-192.png',
                '/icon-512.png',
                '/apple-touch-icon.png'
            ]);
        })
    );
});

self.addEventListener('fetch', event => {
    event.respondWith(
        caches.match(event.request).then(response => {
            return response || fetch(event.request);
        })
    );
});