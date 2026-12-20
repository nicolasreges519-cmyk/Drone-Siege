# Drone Siege

Jogo de tiro 3D contra ondas de drones. Mira pelo giroscópio, sem usar a câmera.

## Publicar no GitHub (pelo celular)
1. No github.com, crie um repositório novo (público).
2. Add file → Upload files → envie: index.html, manifest.json, sw.js, icon.svg.
3. Settings → Pages → Branch: main, pasta / (root) → Save.
4. Abra o link https://SEU-USUARIO.github.io/NOME-DO-REPO/ no Chrome do celular.
5. Menu ⋮ → Adicionar à tela inicial. Ele abre como app em tela cheia.

## Controles
- Mova o celular para mirar. Arraste a tela para ajuste fino.
- FIRE atira, AIM dá zoom, ↻ recarrega, ◎ recentraliza a mira.
- Cada drone derrubado dá moedas L para comprar armas melhores.

## Multijogador (2 times, até 16 pessoas)
- Um jogador toca em CRIAR SALA e passa o código de 4 letras. Os outros digitam o código em ENTRAR.
- O anfitrião inicia a partida de 5 minutos. Times se dividem sozinhos e dá para trocar de time no lobby.
- Precisa de internet só para conectar. Depois os celulares conversam direto (WebRTC).
- Esquerda da tela: arraste para andar. Direita: ajuste fino da mira. Tiro na cabeça dá dano dobrado.

## Sons reais das armas
O jogo sintetiza o tiro de cada calibre. Para usar gravações reais, crie a pasta `sounds/` e coloque um arquivo por arma com o nome em minúsculas, por exemplo `sounds/viper.mp3`, `sounds/kodiak.mp3`. Se o arquivo existir, ele substitui o som sintetizado.

## Oficina e Supply Drops
- **Caixa grátis:** 2 peças, renova todo dia às 8h (horário do celular).
- **Caixa de suprimentos:** 3 peças, custa 1000 moedas (L) e tem mais chance de raras.
- **Moedas:** cada abate em partida online dá 50 L. Abates em modo solo dão menos.
- Peça repetida vira 150 L. As peças (boca, cano, mira, gatilho, pente, empunhadura) são equipadas na OFICINA, por arma.

## Rádio do time
Em partida por times, o botão 📻 (canto superior esquerdo) funciona como rádio: segure para falar. Só o seu time ouve. A voz sai com efeito de rádio (apito ao ligar, chiado, voz arranhada). Precisa permitir o microfone quando o navegador pedir.

## Treino
Botão TREINO no menu: tutorial passo a passo dos controles, depois bots que atiram de volta. Toque em + BOT para chamar mais. Não dá moedas.