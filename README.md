<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Top Consig - Seu Blog Financeiro</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        .gradient-text {
            background: linear-gradient(90deg, #22c55e, #16a34a);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }
        .post-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
        }
        .featured-post {
            background: linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)), url('https://images.unsplash.com/photo-1450101499163-c8848c66ca85?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80');
            background-size: cover;
            background-position: center;
        }
        .newsletter-input:focus {
            outline: none;
            box-shadow: 0 0 0 2px #3b82f6;
        }
    </style>
</head>
<body class="bg-gray-50 font-sans">
    <!-- Header -->
    <header class="bg-white shadow-sm sticky top-0 z-50">
        <div class="container mx-auto px-4 py-3 flex justify-between items-center">
            <div class="flex items-center space-x-2">
                <i class="fas fa-chart-line text-blue-500 text-2xl"></i>
                <h1 class="text-2xl font-bold gradient-text">Top Consig</h1>
            </div>
            
            <nav class="hidden md:flex space-x-8">
                <a href="#" class="text-gray-700 hover:text-blue-500 font-medium">Início</a>
                <a href="#" class="text-gray-700 hover:text-blue-500 font-medium">Investimentos</a>
                <a href="#" class="text-gray-700 hover:text-blue-500 font-medium">Economia</a>
                <a href="#" class="text-gray-700 hover:text-blue-500 font-medium">Finanças Pessoais</a>
                <a href="#" class="text-gray-700 hover:text-blue-500 font-medium">Sobre</a>
            </nav>
            
            <div class="flex items-center space-x-4">
                <button class="md:hidden text-gray-700">
                    <i class="fas fa-bars text-xl"></i>
                </button>
                <button class="hidden md:block bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded-md font-medium transition duration-300">
                    <i class="fas fa-user mr-2"></i>Login
                </button>
            </div>
        </div>
    </header>

    <!-- Mobile Menu (hidden by default) -->
    <div class="md:hidden bg-white shadow-lg hidden" id="mobileMenu">
        <div class="container mx-auto px-4 py-3 flex flex-col space-y-3">
            <a href="#" class="text-gray-700 hover:text-blue-500 font-medium py-2 border-b">Início</a>
            <a href="#" class="text-gray-700 hover:text-blue-500 font-medium py-2 border-b">Investimentos</a>
            <a href="#" class="text-gray-700 hover:text-blue-500 font-medium py-2 border-b">Economia</a>
            <a href="#" class="text-gray-700 hover:text-blue-500 font-medium py-2 border-b">Finanças Pessoais</a>
            <a href="#" class="text-gray-700 hover:text-blue-500 font-medium py-2 border-b">Sobre</a>
            <button class="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded-md font-medium transition duration-300 w-full">
                <i class="fas fa-user mr-2"></i>Login
            </button>
        </div>
    </div>

    <!-- Featured Post -->
    <section class="featured-post text-white">
        <div class="container mx-auto px-4 py-20 md:py-32">
            <div class="max-w-2xl">
                <span class="bg-blue-500 text-white text-xs font-semibold px-3 py-1 rounded-full">DESTAQUE</span>
                <h2 class="text-3xl md:text-5xl font-bold mt-4 leading-tight">Como investir em tempos de crise econômica</h2>
                <p class="mt-4 text-gray-200">Descubra estratégias comprovadas para proteger e fazer crescer seu dinheiro mesmo em períodos de instabilidade financeira.</p>
                <div class="mt-6 flex items-center">
                    <img src="https://randomuser.me/api/portraits/women/44.jpg" alt="Autor" class="w-10 h-10 rounded-full border-2 border-white">
                    <div class="ml-3">
                        <p class="font-medium">Yuri Arruda</p>
                        <p class="text-sm text-gray-300">15 de Junho, 2023 • 8 min de leitura</p>
                    </div>
                </div>
                <button class="mt-6 bg-white text-blue-500 hover:bg-gray-100 px-6 py-3 rounded-md font-semibold transition duration-300">
                    Ler Artigo Completo <i class="fas fa-arrow-right ml-2"></i>
                </button>
            </div>
        </div>
    </section>

    <!-- Main Content -->
    <main class="container mx-auto px-4 py-12">
        <div class="flex flex-col lg:flex-row gap-8">
            <!-- Articles Section -->
            <div class="lg:w-2/3">
                <h2 class="text-2xl font-bold text-gray-800 mb-6 flex items-center">
                    <i class="fas fa-newspaper text-blue-500 mr-3"></i> Artigos Recentes
                </h2>
                
                <div class="grid md:grid-cols-2 gap-6">
                    <!-- Article 1 -->
                    <article class="bg-white rounded-lg shadow-md overflow-hidden post-card transition duration-300">
                        <img src="https://images.unsplash.com/photo-1554224155-6726b3ff858f?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1511&q=80" alt="Investimentos" class="w-full h-48 object-cover">
                        <div class="p-6">
                            <div class="flex items-center text-sm text-gray-500 mb-2">
                                <span class="bg-green-100 text-green-800 px-2 py-1 rounded-full text-xs font-medium">Investimentos</span>
                                <span class="mx-2">•</span>
                                <span>12 de Junho, 2023</span>
                            </div>
                            <h3 class="text-xl font-bold text-gray-800 mb-3">Guia completo para iniciantes em ações</h3>
                            <p class="text-gray-600 mb-4">Aprenda os conceitos básicos para começar a investir na bolsa de valores com segurança e confiança.</p>
                            <div class="flex justify-between items-center">
                                <div class="flex items-center">
                                    <img src="https://randomuser.me/api/portraits/men/32.jpg" alt="Autor" class="w-8 h-8 rounded-full">
                                    <span class="ml-2 text-sm font-medium text-gray-700">Yuri Arruda</span>
                                </div>
                                <a href="#" class="text-blue-500 hover:text-blue-700 text-sm font-medium">Ler mais →</a>
                            </div>
                        </div>
                    </article>
                    
                    <!-- Article 2 -->
                    <article class="bg-white rounded-lg shadow-md overflow-hidden post-card transition duration-300">
                        <img src="https://images.unsplash.com/photo-1454165804606-0a450af47c36?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="Finanças Pessoais" class="w-full h-48 object-cover">
                        <div class="p-6">
                            <div class="flex items-center text-sm text-gray-500 mb-2">
                                <span class="bg-purple-100 text-purple-800 px-2 py-1 rounded-full text-xs font-medium">Finanças Pessoais</span>
                                <span class="mx-2">•</span>
                                <span>8 de Junho, 2023</span>
                            </div>
                            <h3 class="text-xl font-bold text-gray-800 mb-3">10 hábitos para alcançar a independência financeira</h3>
                            <p class="text-gray-600 mb-4">Descubra as práticas diárias que podem transformar sua relação com o dinheiro e acelerar sua liberdade financeira.</p>
                            <div class="flex justify-between items-center">
                                <div class="flex items-center">
                                    <img src="https://randomuser.me/api/portraits/women/68.jpg" alt="Autor" class="w-8 h-8 rounded-full">
                                    <span class="ml-2 text-sm font-medium text-gray-700">Yuri Arruda</span>
                                </div>
                                <a href="#" class="text-blue-500 hover:text-blue-700 text-sm font-medium">Ler mais →</a>
                            </div>
                        </div>
                    </article>
                    
                    <!-- Article 3 -->
                    <article class="bg-white rounded-lg shadow-md overflow-hidden post-card transition duration-300">
                        <img src="https://images.unsplash.com/photo-1535320903710-d993d3d77d29?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="Economia" class="w-full h-48 object-cover">
                        <div class="p-6">
                            <div class="flex items-center text-sm text-gray-500 mb-2">
                                <span class="bg-yellow-100 text-yellow-800 px-2 py-1 rounded-full text-xs font-medium">Economia</span>
                                <span class="mx-2">•</span>
                                <span>5 de Junho, 2023</span>
                            </div>
                            <h3 class="text-xl font-bold text-gray-800 mb-3">O impacto da inflação nos seus investimentos</h3>
                            <p class="text-gray-600 mb-4">Entenda como a inflação afeta seu poder de compra e quais investimentos podem proteger seu patrimônio.</p>
                            <div class="flex justify-between items-center">
                                <div class="flex items-center">
                                    <img src="https://randomuser.me/api/portraits/men/75.jpg" alt="Autor" class="w-8 h-8 rounded-full">
                                    <span class="ml-2 text-sm font-medium text-gray-700">Yuri Arruda</span>
                                </div>
                                <a href="#" class="text-blue-500 hover:text-blue-700 text-sm font-medium">Ler mais →</a>
                            </div>
                        </div>
                    </article>
                    
                    <!-- Article 4 -->
                    <article class="bg-white rounded-lg shadow-md overflow-hidden post-card transition duration-300">
                        <img src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="Criptomoedas" class="w-full h-48 object-cover">
                        <div class="p-6">
                            <div class="flex items-center text-sm text-gray-500 mb-2">
                                <span class="bg-indigo-100 text-indigo-800 px-2 py-1 rounded-full text-xs font-medium">Criptomoedas</span>
                                <span class="mx-2">•</span>
                                <span>1 de Junho, 2023</span>
                            </div>
                            <h3 class="text-xl font-bold text-gray-800 mb-3">O futuro das criptomoedas: o que esperar para 2024</h3>
                            <p class="text-gray-600 mb-4">Análise das principais tendências e projeções para o mercado de criptoativos no próximo ano.</p>
                            <div class="flex justify-between items-center">
                                <div class="flex items-center">
                                    <img src="https://randomuser.me/api/portraits/men/42.jpg" alt="Autor" class="w-8 h-8 rounded-full">
                                    <span class="ml-2 text-sm font-medium text-gray-700">Yuri Arruda</span>
                                </div>
                                <a href="#" class="text-blue-500 hover:text-blue-700 text-sm font-medium">Ler mais →</a>
                            </div>
                        </div>
                    </article>
                </div>
                
                <!-- Pagination -->
                <div class="mt-10 flex justify-center">
                    <nav class="flex items-center space-x-1">
                        <button class="px-3 py-1 rounded-md bg-blue-500 text-white">
                            1
                        </button>
                        <button class="px-3 py-1 rounded-md hover:bg-gray-200">
                            2
                        </button>
                        <button class="px-3 py-1 rounded-md hover:bg-gray-200">
                            3
                        </button>
                        <button class="px-3 py-1 rounded-md hover:bg-gray-200">
                            <i class="fas fa-ellipsis-h"></i>
                        </button>
                        <button class="px-3 py-1 rounded-md hover:bg-gray-200">
                            8
                        </button>
                        <button class="px-3 py-1 rounded-md hover:bg-gray-200">
                            <i class="fas fa-chevron-right"></i>
                        </button>
                    </nav>
                </div>
            </div>
            
            <!-- Sidebar -->
            <div class="lg:w-1/3 space-y-8">
                <!-- About Widget -->
                <div class="bg-white p-6 rounded-lg shadow-md">
                    <h3 class="text-lg font-bold text-gray-800 mb-4 flex items-center">
                        <i class="fas fa-info-circle text-blue-500 mr-2"></i> Sobre o Blog
                    </h3>
                    <img src="https://images.unsplash.com/photo-1454165804606-0a450af47c36?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="Sobre" class="w-full h-32 object-cover rounded-md mb-4">
                    <p class="text-gray-600 mb-4">Top Consig é seu guia completo para crédito consignado. Nossa missão é democratizar o acesso a melhores taxas e condições de empréstimos.</p>
                    <button class="w-full bg-blue-500 hover:bg-blue-600 text-white py-2 rounded-md font-medium transition duration-300">
                        Saiba Mais
                    </button>
                </div>
                
                <!-- Categories Widget -->
                <div class="bg-white p-6 rounded-lg shadow-md">
                    <h3 class="text-lg font-bold text-gray-800 mb-4 flex items-center">
                        <i class="fas fa-folder-open text-blue-500 mr-2"></i> Categorias
                    </h3>
                    <ul class="space-y-2">
                        <li>
                            <a href="#" class="flex justify-between items-center text-gray-700 hover:text-blue-500">
                                <span>Investimentos</span>
                                <span class="bg-gray-100 text-gray-800 text-xs font-medium px-2 py-1 rounded-full">24</span>
                            </a>
                        </li>
                        <li>
                            <a href="#" class="flex justify-between items-center text-gray-700 hover:text-blue-500">
                                <span>Finanças Pessoais</span>
                                <span class="bg-gray-100 text-gray-800 text-xs font-medium px-2 py-1 rounded-full">18</span>
                            </a>
                        </li>
                        <li>
                            <a href="#" class="flex justify-between items-center text-gray-700 hover:text-blue-500">
                                <span>Economia</span>
                                <span class="bg-gray-100 text-gray-800 text-xs font-medium px-2 py-1 rounded-full">12</span>
                            </a>
                        </li>
                        <li>
                            <a href="#" class="flex justify-between items-center text-gray-700 hover:text-blue-500">
                                <span>Criptomoedas</span>
                                <span class="bg-gray-100 text-gray-800 text-xs font-medium px-2 py-1 rounded-full">9</span>
                            </a>
                        </li>
                        <li>
                            <a href="#" class="flex justify-between items-center text-gray-700 hover:text-blue-500">
                                <span>Imóveis</span>
                                <span class="bg-gray-100 text-gray-800 text-xs font-medium px-2 py-1 rounded-full">7</span>
                            </a>
                        </li>
                    </ul>
                </div>
                
                <!-- Popular Posts -->
                <div class="bg-white p-6 rounded-lg shadow-md">
                    <h3 class="text-lg font-bold text-gray-800 mb-4 flex items-center">
                        <i class="fas fa-fire text-blue-500 mr-2"></i> Populares
                    </h3>
                    <div class="space-y-4">
                        <div class="flex items-start">
                            <div class="flex-shrink-0 w-16 h-16 bg-gray-200 rounded-md overflow-hidden">
                                <img src="https://images.unsplash.com/photo-1554224155-6726b3ff858f?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1511&q=80" alt="Post" class="w-full h-full object-cover">
                            </div>
                            <div class="ml-3">
                                <a href="#" class="text-sm font-medium text-gray-800 hover:text-blue-500 leading-tight">Como montar uma carteira diversificada</a>
                                <p class="text-xs text-gray-500 mt-1">1.2K visualizações</p>
                            </div>
                        </div>
                        <div class="flex items-start">
                            <div class="flex-shrink-0 w-16 h-16 bg-gray-200 rounded-md overflow-hidden">
                                <img src="https://images.unsplash.com/photo-1535320903710-d993d3d77d29?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="Post" class="w-full h-full object-cover">
                            </div>
                            <div class="ml-3">
                                <a href="#" class="text-sm font-medium text-gray-800 hover:text-blue-500 leading-tight">Fundos imobiliários: vale a pena investir?</a>
                                <p class="text-xs text-gray-500 mt-1">980 visualizações</p>
                            </div>
                        </div>
                        <div class="flex items-start">
                            <div class="flex-shrink-0 w-16 h-16 bg-gray-200 rounded-md overflow-hidden">
                                <img src="https://images.unsplash.com/photo-1450101499163-c8848c66ca85?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="Post" class="w-full h-full object-cover">
                            </div>
                            <div class="ml-3">
                                <a href="#" class="text-sm font-medium text-gray-800 hover:text-blue-500 leading-tight">5 erros comuns de iniciantes na bolsa</a>
                                <p class="text-xs text-gray-500 mt-1">850 visualizações</p>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- Newsletter -->
                <div class="bg-gradient-to-r from-blue-500 to-blue-600 p-6 rounded-lg shadow-md text-white">
                    <h3 class="text-lg font-bold mb-2 flex items-center">
                        <i class="fas fa-envelope mr-2"></i> Newsletter
                    </h3>
                    <p class="text-sm mb-4">Inscreva-se para receber as melhores dicas financeiras diretamente no seu e-mail.</p>
                    <form class="space-y-3">
                        <input type="text" placeholder="Seu nome" class="w-full px-4 py-2 rounded-md newsletter-input">
                        <input type="email" placeholder="Seu e-mail" class="w-full px-4 py-2 rounded-md newsletter-input">
                        <button type="submit" class="w-full bg-white text-blue-500 hover:bg-gray-100 font-medium py-2 rounded-md transition duration-300">
                            Assinar <i class="fas fa-paper-plane ml-1"></i>
                        </button>
                    </form>
                </div>
                
                <!-- Tags -->
                <div class="bg-white p-6 rounded-lg shadow-md">
                    <h3 class="text-lg font-bold text-gray-800 mb-4 flex items-center">
                        <i class="fas fa-tags text-blue-500 mr-2"></i> Tags
                    </h3>
                    <div class="flex flex-wrap gap-2">
                        <a href="#" class="bg-gray-100 hover:bg-gray-200 text-gray-800 text-sm px-3 py-1 rounded-full">Ações</a>
                        <a href="#" class="bg-gray-100 hover:bg-gray-200 text-gray-800 text-sm px-3 py-1 rounded-full">Tesouro Direto</a>
                        <a href="#" class="bg-gray-100 hover:bg-gray-200 text-gray-800 text-sm px-3 py-1 rounded-full">CDB</a>
                        <a href="#" class="bg-gray-100 hover:bg-gray-200 text-gray-800 text-sm px-3 py-1 rounded-full">Bitcoin</a>
                        <a href="#" class="bg-gray-100 hover:bg-gray-200 text-gray-800 text-sm px-3 py-1 rounded-full">ETF</a>
                        <a href="#" class="bg-gray-100 hover:bg-gray-200 text-gray-800 text-sm px-3 py-1 rounded-full">Poupança</a>
                        <a href="#" class="bg-gray-100 hover:bg-gray-200 text-gray-800 text-sm px-3 py-1 rounded-full">FII</a>
                        <a href="#" class="bg-gray-100 hover:bg-gray-200 text-gray-800 text-sm px-3 py-1 rounded-full">Juros</a>
                    </div>
                </div>
            </div>
        </div>
    </main>

    <!-- Market Data Ticker -->
    <div class="bg-gray-800 text-white py-3 overflow-hidden">
        <div class="container mx-auto px-4">
            <div class="flex items-center">
                <div class="flex-shrink-0 font-medium mr-6">
                    <i class="fas fa-chart-line text-blue-400 mr-2"></i> Mercados:
                </div>
                <div class="flex-1 overflow-hidden">
                    <div class="whitespace-nowrap animate-marquee">
                        <span class="mx-4">IBOVESPA: 118.456 <span class="text-green-400">+1,23%</span></span>
                        <span class="mx-4">DÓLAR: R$ 4,92 <span class="text-red-400">-0,45%</span></span>
                        <span class="mx-4">BITCOIN: $ 30.456 <span class="text-green-400">+5,67%</span></span>
                        <span class="mx-4">S&P 500: 4.321 <span class="text-green-400">+0,89%</span></span>
                        <span class="mx-4">OURO: $ 1.923 <span class="text-red-400">-0,32%</span></span>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-300 pt-12 pb-6">
        <div class="container mx-auto px-4">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-8">
                <div>
                    <h3 class="text-white text-lg font-bold mb-4 flex items-center">
                        <i class="fas fa-chart-line text-blue-500 mr-2"></i> Top Consig
                    </h3>
                    <p class="mb-4">Seu guia completo para consignados e crédito inteligente.</p>
                    <div class="flex space-x-4">
                        <a href="#" class="text-gray-400 hover:text-white">
                            <i class="fab fa-facebook-f"></i>
                        </a>
                        <a href="#" class="text-gray-400 hover:text-white">
                            <i class="fab fa-twitter"></i>
                        </a>
                        <a href="#" class="text-gray-400 hover:text-white">
                            <i class="fab fa-instagram"></i>
                        </a>
                        <a href="#" class="text-gray-400 hover:text-white">
                            <i class="fab fa-linkedin-in"></i>
                        </a>
                        <a href="#" class="text-gray-400 hover:text-white">
                            <i class="fab fa-youtube"></i>
                        </a>
                    </div>
                </div>
                
                <div>
                    <h3 class="text-white text-lg font-bold mb-4">Links Úteis</h3>
                    <ul class="space-y-2">
                        <li><a href="#" class="hover:text-white">Termos de Uso</a></li>
                        <li><a href="#" class="hover:text-white">Política de Privacidade</a></li>
                        <li><a href="#" class="hover:text-white">Isenção de Responsabilidade</a></li>
                        <li><a href="#" class="hover:text-white">FAQ</a></li>
                        <li><a href="#" class="hover:text-white">Contato</a></li>
                    </ul>
                </div>
                
                <div>
                    <h3 class="text-white text-lg font-bold mb-4">Categorias</h3>
                    <ul class="space-y-2">
                        <li><a href="#" class="hover:text-white">Investimentos</a></li>
                        <li><a href="#" class="hover:text-white">Finanças Pessoais</a></li>
                        <li><a href="#" class="hover:text-white">Economia</a></li>
                        <li><a href="#" class="hover:text-white">Criptomoedas</a></li>
                        <li><a href="#" class="hover:text-white">Imóveis</a></li>
                    </ul>
                </div>
                
                <div>
                    <h3 class="text-white text-lg font-bold mb-4">Newsletter</h3>
                    <p class="mb-4">Assine nossa newsletter para receber as melhores dicas financeiras.</p>
                    <form class="flex">
                        <input type="email" placeholder="Seu e-mail" class="px-4 py-2 rounded-l-md w-full text-gray-800">
                        <button class="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded-r-md">
                            <i class="fas fa-paper-plane"></i>
                        </button>
                    </form>
                </div>
            </div>
            
            <div class="border-t border-gray-800 pt-6 flex flex-col md:flex-row justify-between items-center">
                <p>© 2019-2023 Top Consig. Todos os direitos reservados.</p>
                <div class="mt-4 md:mt-0">
                    <img src="https://via.placeholder.com/200x50?text=Secure+Payments" alt="Métodos de pagamento" class="h-8">
                </div>
            </div>
        </div>
    </footer>

    <!-- Back to Top Button -->
    <button id="backToTop" class="fixed bottom-6 right-6 bg-blue-500 text-white w-12 h-12 rounded-full shadow-lg hidden items-center justify-center">
        <i class="fas fa-arrow-up"></i>
    </button>

    <script>
        // Mobile Menu Toggle
        document.querySelector('header button.md\\:hidden').addEventListener('click', function() {
            const menu = document.getElementById('mobileMenu');
            menu.classList.toggle('hidden');
        });

        // Back to Top Button
        const backToTopButton = document.getElementById('backToTop');
        
        window.addEventListener('scroll', function() {
            if (window.pageYOffset > 300) {
                backToTopButton.classList.remove('hidden');
                backToTopButton.classList.add('flex');
            } else {
                backToTopButton.classList.add('hidden');
                backToTopButton.classList.remove('flex');
            }
        });
        
        backToTopButton.addEventListener('click', function() {
            window.scrollTo({
                top: 0,
                behavior: 'smooth'
            });
        });

        // Marquee Animation
        const marquee = document.querySelector('.animate-marquee');
        marquee.innerHTML += marquee.innerHTML;
    </script>
</body>
</html>
