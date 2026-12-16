# Grand Prix Legend F1 — 30 Circuitos (Versão 8)

Jogo de corrida de Fórmula 1 para celular e computador, em um único `index.html` (PWA, funciona offline após a primeira abertura).

## O jogo

- **Grid de largada com 10 carros**: você larga em **P10** contra 9 rivais com nome, número e cor próprios (Vetor, Rossi, Hamilton, Sainz, Piastri, Russell, Alonso, Ocon e Tsunoda), com luzes de largada e câmera afastada para ver o grid inteiro.
- **Posição ao vivo na tela** (P1–P10, verde quando está no pódio), aviso a cada ultrapassagem, nome/posição sobre cada rival e pontinhos dos rivais na barra de progresso.
- **Só ganha a bandeirada com troféu e passa de fase quem chega até em 3º lugar (P3)**. Fora do pódio (P4–P10), o próximo circuito não libera e o botão vira "Tentar de novo — rumo ao P3". Estrelas: P1 = 3, P2 = 2, P3 = 1.
- **Tela inicial nova estilo colagem** (Versão 5): fundo de papel amassado, bandeiras quadriculadas cruzadas, carro de F1 de lado na cor e número do piloto escolhido, estrelas e serpentinas vermelhas, pneu nos cantos, traçado de pista e o menu numa folha de papel com clipe e fita adesiva.
- **Escolha de piloto e carro** na tela inicial: 6 pilotos com número, capacete e talento próprio — Você #1 (equilibrado), Rafa #7 (largada forte), Nina #27 (nitro dura mais), Theo #33 (velocidade máxima +2%), Maya #5 (freio mais forte) e Enzo #99 (batida perde menos velocidade) — mais 8 cores de carro para combinar.
- **Carros mais realistas**, vistos de cima com proporções de F1: asa dianteira com vários elementos e endplates, bico longo com número, suspensão, pneus largos com faixa do composto e calotas com raios girando, sidepods com entrada de ar, espelhos, halo, capacete com viseira, airbox, barbatana, escapamento, luz de chuva piscando e asa traseira com DRS.
- **Sensação de velocidade forte**: o mundo passa bem mais rápido, aceleração e freio mais fortes, linhas de velocidade nas bordas, vinheta em alta velocidade e velocímetro até ~350 km/h. Quanto mais avança no circuito, mais rápido e difícil fica.
- **30 circuitos nomeados por países**, cada um com cenário próprio, terminando na final no **Brasil (Interlagos)**. Pista larga e reta em perspectiva 3D, zebras, torcida, árvores, prédios, palmeiras, deserto e circuitos noturnos com neon.
- **Versão 8**: **velocidade de Fórmula 1 de verdade** — carros mais rápidos (velocímetro perto de 300 km/h já no primeiro circuito, ~320 km/h no meio do campeonato e perto de 350 km/h na final, nitro empurra além), aceleração/freio/direção mais fortes, câmera que aproxima com a velocidade, linhas de velocidade mais densas e longas, riscos de velocidade no asfalto, zebras/faixas/enfeites passando com mais frequência, vibração do carro em alta velocidade e motor mais agudo. As pistas ficaram um pouco mais longas para a corrida não encurtar, e os rivais acompanham o ritmo novo.
- **Versão 7**: **cada país com visual próprio** — antes vários circuitos repetiam o mesmo tema. Agora cada um dos 30 tem cor de chão, área de escape, zebras, tom de asfalto e faixa na cor do país, padrão de chão (pétalas de cerejeira no Japão, mosaicos em Barcelona, tulipas na Holanda, lavandas na França, vinhedos em Ímola, areia no Bahrein/Catar, água em Mônaco/Canadá/Turquia...), enfeites próprios (ciprestes, bordos, jacarandás, acácias, iates, guarda-sóis, supertrees...), um ponto turístico que aparece ao longo da pista (torii, pagode, moinho, roda-gigante, ponte, cúpulas, obelisco, placa do S de Interlagos...) e faixa suspensa com bandeira e nome do país. A tela de circuitos mostra cada cartão na cor do seu país, com o nome do cenário.
- **Versão 6**: **pista bem mais larga e só reta** (sem curvas), **sem moedas** na pista (nitro recarrega sozinho), **física de colisão só no contato real** — nada de contar batida antes de encostar; encostar de lado é só empurrão com faísca — e **carros redesenhados**: corpo largo e cheio, pneus slick grandes, cor da equipe dominante com detalhes brancos discretos.
- **Versão 5**: carro de F1 redesenhado no estilo da referência vista de cima — longo e estreito, bico fino com espinha branca, sidepods e tampa do motor brancos sobre a cor da equipe, asas e assoalho em carbono preto, pneus slick largos com aros escuros.
- **Versão 4**: cores do carro dentro do layout da tela inicial, **pista mais larga**, **sem obstáculos**, **mais velocidade** e **física dos carros ajustada** — ninguém atravessa ninguém: quem vem atrás segura atrás do rival, desvia para o lado livre e, ao encostar, os carros se empurram e perdem velocidade.
- **2 voltas por corrida**: na 2ª volta os rivais ficam mais rápidos e mudam mais de faixa (dificuldade maior), com aviso na tela e "Volta 1/2 · 2/2" no topo.
- Controles: arrastar o dedo, botões ◀ ▶ na tela, freio 🛑 e nitro 🔥 (recarrega sozinho). No computador: setas/WASD e Espaço.
- **Som**: música de fundo bem baixinha, **barulho de motor de Fórmula 1** que sobe de giro com a velocidade e troca de marcha, e **fanfarra de vitória** no pódio. Botão de ligar/desligar som. No celular, o áudio só começa após o primeiro toque (regra do navegador).
- Progresso salvo no aparelho: circuitos liberados, troféus, recordes, piloto e cor do carro.

## Publicação

Copiar o **conteúdo** desta pasta para a pasta clonada do repositório `grand-prix-legend` → commit → **Push origin** → Vercel Ready → abrir https://grand-prix-legend.vercel.app e conferir “Versão 8” no rodapé do menu (se abrir a antiga, fechar e reabrir uma vez).

Arquivos: `index.html`, `manifest.webmanifest`, `icon.svg`, `sw.js`, `README.md`.
