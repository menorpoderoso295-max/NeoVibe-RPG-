# NeoVibe-RPG-
<?php
$host = "localhost";
$db = "neovibe_ucp";
$user = "root";
$pass = "";

$conn = new mysqli($host, $user, $pass, $db);

if ($conn->connect_error) {
    die("Erro de conexão: " . $conn->connect_error);
}

$conn->set_charset("utf8");
?>
$_SESSION["player"] = $username;<?php
session_start();
session_destroy();
header("Location: login.php");
exit;🏠 Dashboard
👤 Meu Perfil
🚗 Meus Veículos
🏡 Minhas Casas
🏢 Empresas
💎 Loja VIP
🏆 Ranking
📜 Punições
⚙ Configurações
🛡 Painel Staff
🚪 Sair========================================
           NeoVibe RPG UCP
========================================

Bem-vindo, Jose!

Nível: 25
Dinheiro: R$ 150.000
Banco: R$ 2.300.000
Score: 350
Horas Jogadas: 147
VIP: Ouro

Último Login:
13/07/2026 20:15

========================================+--------------------+
| 💰 Dinheiro        |
| R$ 150.000         |
+--------------------+

+--------------------+
| 🏦 Banco           |
| R$ 2.300.000       |
+--------------------+

+--------------------+
| ⭐ Nível           |
| 25                 |
+--------------------+

+--------------------+
| 💎 VIP             |
| Ouro               |
+--------------------+CREATE TABLE pix_payments (
    id INT AUTO_INCREMENT PRIMARY KEY,
    player VARCHAR(24) NOT NULL,
    plan VARCHAR(30) NOT NULL,
    amount DECIMAL(10,2) NOT NULL,
    txid VARCHAR(100),
    status ENUM('PENDENTE','PAGO','CANCELADO') DEFAULT 'PENDENTE',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);NeoVibe-UCP/
│
├── app/
├── public/
├── routes/
├── database/
├── storage/
├── resources/
│   ├── views/
│   ├── css/
│   └── js/
├── api/
├── admin/
├── uploads/
├── logs/
└── README.mdNeoVibe-UCP/
├── app/
├── config/
├── public/
├── database/
├── resources/
├── routes/
├── api/
├── admin/
├── uploads/
└── storage/
