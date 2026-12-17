<a href="https://andrefecury.github.io"><img src="assets/hero-v2.svg" width="100%" alt="Cena pixelada de Manaus ao pôr do sol: André Fecury, desenvolvedor Android e backend (Kotlin, Java/Spring, Flutter), sentado na beira do rio com o notebook caçando bugs" /></a>

<img src="assets/ficha-v2.svg" width="100%" alt="Ficha do jogador: classe desenvolvedor Android, guilda Sidia · Samsung (estágio de QA), base Manaus, missão atual BookMind AI. Faculdade: 4 de 8 semestres." />

## <img src="assets/ic-sobre.svg" height="32" align="absmiddle" alt="" /> Sobre mim

Sou estudante de **Ciência da Computação na UNIP** em Manaus e desenvolvo **apps Android** (Kotlin, Java e Flutter) e **backends** (Spring, FastAPI, Supabase e PostgreSQL). Gosto de resolver problemas reais, como avisar quem mora perto do rio quando ele vai subir.

Em paralelo, sou estagiário de **QA de software no Sidia** (Samsung): valido firmware Android, analiso logs para achar a causa raiz de falhas e automatizo testes em Python. Por trabalhar com testes, levo essa mentalidade para os meus projetos: escrevo código pensando em como vou testá-lo.

<img src="assets/cacabugs.svg" width="100%" alt="Animação: uma lupa persegue um bug pixelado até ele virar 'bug corrigido'. Modo caça-bugs ativado desde junho de 2026." />

## <img src="assets/ic-fases.svg" height="32" align="absmiddle" alt="" /> Projetos em destaque

<a href="https://github.com/AndreFecury/aqualerta"><img src="assets/aqualerta.svg" width="100%" alt="AquaAlerta, projeto em destaque: app Android de alerta de cheia e de fumaça para a Amazônia, em Flutter e Supabase. Dados de rio, chuva, qualidade do ar e satélite. 222 testes em Dart e 36 em SQL." /></a>

### [AquaAlerta](https://github.com/AndreFecury/aqualerta) · alerta de cheia e de fumaça na Amazônia

- **Problema:** os dados de rio, chuva e qualidade do ar existem, mas ficam espalhados, e quem mora perto do rio nem sempre recebe o número certo na hora certa.
- **Stack:** Flutter e Dart no app Android; Supabase, PostgreSQL/PostGIS, `pg_cron` e Edge Functions em Deno no backend.
- **Resultado:** 222 testes em Dart, 36 suítes de teste SQL e 29 migrações. Quando o sensor para, o cartão mostra **"sem medição"** em vez de um número velho. [Baixe o APK no site](https://andrefecury.github.io/Aqualerta/).

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/AndreFecury/QR-Acesso">QR Acesso</a></h3>
      <a href="https://github.com/AndreFecury/QR-Acesso"><img src="assets/qracesso.svg" width="100%" alt="QR Acesso: guarda o QR Code da catraca da faculdade e mostra em tela cheia, até sem internet. Android e Kotlin." /></a>
      <ul>
        <li><b>Problema:</b> procurar o print da carteirinha digital na hora de passar pela catraca.</li>
        <li><b>Stack:</b> Kotlin, Jetpack Compose, Material 3 e Google ML Kit.</li>
        <li><b>Resultado:</b> detecta e recorta o QR Code do print offline e o abre em tela cheia, sem login e sem permissões perigosas.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://andrefecury.github.io/#projetos">BookMind AI</a> <sub>em criação</sub></h3>
      <a href="https://andrefecury.github.io/#projetos"><img src="assets/bookmind.svg" width="100%" alt="BookMind AI: leitor de livros com inteligência artificial que explica o trecho selecionado, em React Native, Node e PostgreSQL com pgvector. Em criação." /></a>
      <ul>
        <li><b>Problema:</b> ler um livro difícil e travar em um trecho sem ter a quem perguntar.</li>
        <li><b>Stack:</b> React Native, Node e PostgreSQL com pgvector.</li>
        <li><b>Resultado:</b> em desenvolvimento, ainda sem versão publicada. <sub><img src="assets/ic-lock.svg" height="14" align="absmiddle" alt="" /> privado</sub></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/AndreFecury/ota-server">Servidor OTA</a> <sub>+ <a href="https://github.com/AndreFecury/ota-console">ota-console</a></sub></h3>
      <a href="https://github.com/AndreFecury/ota-server"><img src="assets/ota.svg" width="100%" alt="OTA Server: servidor que libera atualizações de aparelhos por etapas e pausa sozinho quando muitos falham, em Java, Spring Boot e PostgreSQL, com app de console em Kotlin." /></a>
      <ul>
        <li><b>Problema:</b> liberar uma atualização para todos os aparelhos de uma vez e só descobrir depois que ela quebra.</li>
        <li><b>Stack:</b> Java, Spring Boot e PostgreSQL no servidor; Kotlin, Jetpack Compose, Room e WorkManager no app de console.</li>
        <li><b>Resultado:</b> libera por percentual da frota e pausa sozinho acima de 10% de falha. Na simulação com 35% de falha, pausou depois de 50 relatórios. 43 testes no servidor e 23 no app, verdes no CI. O app roda no emulador e funciona sem internet. <sub><img src="assets/ic-lock.svg" height="14" align="absmiddle" alt="" /> privado</sub></li>
      </ul>
    </td>
    <td width="50%" valign="top" align="center">
      <h3><a href="https://github.com/AndreFecury/ota-console">ota-console</a> <sub>no emulador</sub></h3>
      <a href="https://github.com/AndreFecury/ota-console"><img src="assets/ota-console.gif" width="220" alt="Gravação do app ota-console no emulador: lista de rollouts, um rollout pausado sozinho pelo servidor e uma pausa feita sem internet que é enviada quando a rede volta." /></a>
    </td>
  </tr>
</table>

### Outros projetos

<a href="https://github.com/AndreFecury/Picped"><img src="assets/picped.svg" width="100%" alt="Picped: compara preços de supermercados em Manaus com dados da comunidade validados pelo GPS; API REST em FastAPI e PostgreSQL e app Android em Flutter. 135 testes, 46 endpoints, CI verde." /></a>

**[Picped](https://github.com/AndreFecury/Picped)**: comparador de preços de supermercados de Manaus, com API em **FastAPI e PostgreSQL** e app Android em **Flutter**.

### Primeiros projetos e faculdade

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/AndreFecury/Cubo-Magico-3D">Cubo mágico 3D</a></h3>
      <a href="https://github.com/AndreFecury/Cubo-Magico-3D"><img src="assets/cubo.svg" width="100%" alt="Cubo mágico 3D para Android, feito no MIT App Inventor" /></a>
      <p>Cubo mágico 3x3 interativo em 3D para Android, feito no <b>MIT App Inventor</b>: as faces giram com o toque.</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/AndreFecury/Jogo-de-Terror-3D">Jogo de terror 3D</a></h3>
      <a href="https://github.com/AndreFecury/Jogo-de-Terror-3D"><img src="assets/jogo.svg" width="100%" alt="Jogo de terror 3D em Unity e C#" /></a>
      <p>Jogo de terror em primeira pessoa feito na <b>Unity</b> com <b>C#</b>.</p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/AndreFecury/AES-python"><img src="assets/aes.svg" width="100%" alt="Criptografia AES em Python" /></a>
      <p><b><a href="https://github.com/AndreFecury/AES-python">Criptografia AES</a></b><br /><sub>AES-256 em Python com menu no terminal (APS)</sub></p>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/AndreFecury/BD_POO"><img src="assets/bdpoo.svg" width="100%" alt="Banco de dados e POO em Python, PostgreSQL e Docker" /></a>
      <p><b><a href="https://github.com/AndreFecury/BD_POO">Banco de dados e POO</a></b><br /><sub>CRUD com SQLite, PostgreSQL com Docker e POO em Python</sub></p>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/AndreFecury/Faculdade-CC"><img src="assets/faculdade.svg" width="100%" alt="Faculdade: exercícios e trabalhos das disciplinas de Ciência da Computação na UNIP. C e Python." /></a>
      <p><b><a href="https://github.com/AndreFecury/Faculdade-CC">Atividades do curso</a></b><br /><sub>Exercícios das disciplinas, em C e Python</sub></p>
    </td>
  </tr>
</table>

## <img src="assets/ic-missao.svg" height="32" align="absmiddle" alt="" /> Missão atual: Sidia · Samsung

| Atividade | Na prática |
|---|---|
| <img src="assets/ic-teste.svg" width="28" height="28" align="absmiddle" alt="" /> Testes e validação de firmware | Testes funcionais e de regressão em atualizações OTA (FOTA/FUS) de dispositivos Android |
| <img src="assets/ic-logs.svg" width="28" height="28" align="absmiddle" alt="" /> Análise de logs e causa raiz | Investigo logs do sistema para isolar a origem dos defeitos e reportá-los com precisão |
| <img src="assets/ic-auto.svg" width="28" height="28" align="absmiddle" alt="" /> Automação com Python | Scripts que executam testes repetitivos e coletam resultados, em times ágeis (Scrum) |

## <img src="assets/ic-mapa.svg" height="32" align="absmiddle" alt="" /> Mapa da jornada

<img src="assets/mapa-v3.svg" width="100%" alt="Mapa da jornada. Mundo 1, projetos: início na UNIP (fev 2025), AES (dez 2025), cubo 3D e jogo em Unity (mar 2026), AquAlerta (mai 2026) e BookMind AI, em criação. Mundo 2, em destaque: Sidia · Samsung, estágio de QA desde jun 2026." />

## <img src="assets/ic-inventario.svg" height="32" align="absmiddle" alt="" /> Inventário

<img src="assets/conquistas.svg" width="100%" alt="Conquistas desbloqueadas, desenvolvimento primeiro: Kotlin, Java, Spring, Flutter, Python, SQL, Docker, Git, Android, Unity, C#. Depois, QA: testes, regressão, FOTA/FUS, logs, Scrum e inglês." />

## <img src="assets/ic-contato.svg" height="32" align="absmiddle" alt="" /> Player 2, aperte start

<p>
  <a href="https://www.linkedin.com/in/andr%C3%A9-fecury-54a583313"><img src="assets/btn-linkedin.svg" width="31%" alt="LinkedIn" /></a>
  <a href="https://andrefecury.github.io"><img src="assets/btn-portfolio.svg" width="31%" alt="Portfólio" /></a>
  <a href="mailto:fecury.andre5@gmail.com"><img src="assets/btn-email.svg" width="31%" alt="E-mail: fecury.andre5@gmail.com" /></a>
</p>

<sub>Artes em pixel art feitas sob medida para este perfil, geradas como SVG animado.</sub>
