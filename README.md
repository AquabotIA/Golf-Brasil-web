# Golf Brasil Web

<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>Golf Brasil</title>
  <style>
    body { margin: 0; overflow: hidden; background: #1a3b2b; touch-action: none; }
    canvas { display: block; width: 100vw; height: 100vh; }
    #ui { position: absolute; top: 10px; left: 10px; color: white; font-family: sans-serif; }
  </style>
</head>
<body>
  <canvas id="gameCanvas"></canvas>
  <div id="ui">
    <span id="strokes">Tacadas: 0</span>
    <button id="btnSair" style="margin-left:10px;">Sair</button>
  </div>
  <script src="game.js"></script>
</body>
</html>

const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
let W, H;

function resize() {
  W = canvas.width = window.innerWidth;
  H = canvas.height = window.innerHeight;
}
window.addEventListener('resize', resize);
resize();

// Estado simples do jogo (exemplo: bola e alvo)
const ball = { x: W/2, y: H - 150, r: 12, vx: 0, vy: 0, moving: false };
const hole = { x: W/2, y: 120, r: 18 };
let strokes = 0;

// Controle de toque: arraste para definir força e direção
let touchStart = null;
canvas.addEventListener('touchstart', (e) => {
  if (ball.moving) return;
  touchStart = { x: e.touches[0].clientX, y: e.touches[0].clientY };
});
canvas.addEventListener('touchmove', (e) => {
  if (!touchStart || ball.moving) return;
  e.preventDefault();
  // Preview opcional da força
});
canvas.addEventListener('touchend', (e) => {
  if (!touchStart || ball.moving) return;
  const end = { x: e.changedTouches[0].clientX, y: e.changedTouches[0].clientY };
  const dx = end.x - touchStart.x;
  const dy = end.y - touchStart.y;
  const power = Math.min(Math.hypot(dx, dy) / 50, 20); // limite de força
  const angle = Math.atan2(dy, dx);
  ball.vx = Math.cos(angle) * power;
  ball.vy = Math.sin(angle) * power;
  ball.moving = true;
  strokes++;
  document.getElementById('strokes').textContent = `Tacadas: ${strokes}`;
  touchStart = null;
});

// Atualização e desenho
function update() {
  if (ball.moving) {
    ball.x += ball.vx;
    ball.y += ball.vy;
    ball.vx *= 0.98; // atrito
    ball.vy *= 0.98;
    if (Math.hypot(ball.vx, ball.vy) < 0.1) ball.moving = false;
    // Verifica se entrou no buraco (simplificado)
    if (Math.hypot(ball.x - hole.x, ball.y - hole.y) < hole.r) {
      alert(`Parabéns! Você completou em ${strokes} tacadas.`);
      // Aqui você pode chamar a API para enviar a pontuação
      // enviarPontuacao(strokes);
    }
  }
}

function draw() {
  ctx.clearRect(0, 0, W, H);
  // Fundo (grama)
  ctx.fillStyle = '#2e7d32';
  ctx.fillRect(0, 0, W, H);
  // Buraco
  ctx.beginPath();
  ctx.arc(hole.x, hole.y, hole.r, 0, Math.PI * 2);
  ctx.fillStyle = '#1b5e20';
  ctx.fill();
  // Bola
  ctx.beginPath();
  ctx.arc(ball.x, ball.y, ball.r, 0, Math.PI * 2);
  ctx.fillStyle = 'white';
  ctx.fill();
}

function loop() {
  update();
  draw();
  requestAnimationFrame(loop);
}
loop();
async function enviarPontuacao(strokes) {
  const token = localStorage.getItem('firebaseToken'); // obtido no login
  const resp = await fetch('https://seu-projeto.vercel.app/api/scores', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${token}` },
    body: JSON.stringify({ course: 'campo-demo', holes: 9, strokes })
  });
  if (resp.ok) console.log('Pontuação enviada!');
}

async function enviarPontuacao(strokes) {
  const token = localStorage.getItem('firebaseToken'); // obtido no login
  const resp = await fetch('https://seu-projeto.vercel.app/api/scores', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${token}` },
    body: JSON.stringify({ course: 'campo-demo', holes: 9, strokes })
  });
  if (resp.ok) console.log('Pontuação enviada!');
}

Base de backend para o jogo Golf Brasil usando Firebase Authentication, Firebase Realtime Database e Vercel Functions.

## Estado atual

Este repositório recebeu a estrutura inicial da API. Na inspeção da branch `main`, havia apenas o arquivo `LICENSE`; o HTML/cliente do jogo ainda precisa ser enviado para a raiz ou para a pasta pública antes de publicar a experiência completa.

## Endpoints

- `GET /api/health` — verifica se a função está respondendo.
- `POST /api/scores` — grava uma pontuação após validar o Firebase ID token.
- `GET /api/leaderboard?course=campo-demo&limit=20` — consulta o ranking do campo.

### Enviar pontuação

Enviar `Authorization: Bearer <Firebase ID token>` e JSON:

```json
{
  "course": "campo-demo",
  "holes": 9,
  "strokes": 42
}
```

O UID é extraído do token verificado no servidor, nunca aceito do corpo da requisição. O histórico é gravado em `scores/{course}/{uid}/{scoreId}` e o melhor resultado individual em `leaderboard/{course}/{uid}`.

**Nota antifraude:** o backend autentica o jogador e valida formato/limites, mas ainda não comprova cada tacada realizada no cliente. Para torneios competitivos, será necessária validação adicional da partida e limites de frequência.

## Firebase

Projeto configurado como referência: `golf-brasil`.

1. No Firebase Console, confirme que Authentication com e-mail/senha está habilitado.
2. Confirme que o Realtime Database está criado na região desejada.
3. Em Configurações do projeto > Contas de serviço, gere uma chave privada do Admin SDK.
4. Não envie o JSON da conta de serviço ao GitHub. Não o coloque no HTML.
5. Publique as regras com Firebase CLI:

```bash
firebase login
firebase use golf-brasil
firebase deploy --only database
```

Se a CLI solicitar, associe o projeto com `firebase use --add`.

## Variáveis na Vercel

Cadastre em Project Settings > Environment Variables:

- `FIREBASE_PROJECT_ID` = `golf-brasil`
- `FIREBASE_DATABASE_URL` = URL exata exibida na página do Realtime Database
- `FIREBASE_CLIENT_EMAIL` = campo `client_email` do JSON da conta de serviço
- `FIREBASE_PRIVATE_KEY` = campo `private_key` do JSON da conta de serviço

Use Production, Preview e Development conforme necessário. Após alterar variáveis, faça novo deploy.

## Publicação na Vercel

1. Importe `AquabotIA/Golf-Brasil-web` em https://vercel.com/new.
2. Framework Preset: Other.
3. Root Directory: `./`.
4. Adicione as quatro variáveis de ambiente acima.
5. Faça Deploy.
6. Teste `/api/health`.

O deploy das funções de API não substitui o cliente do jogo: adicione o HTML, CSS, JS e assets do Golf Brasil antes de considerar a publicação completa.

## Segurança

- As regras em `database.rules.json` negam acesso direto por padrão.
- As funções usam Firebase Admin SDK exclusivamente no servidor.
- Nunca comite arquivos de service account, chaves privadas ou arquivos `.env`.
- Configure os domínios autorizados em Firebase Authentication para o domínio Vercel após o primeiro deploy.
