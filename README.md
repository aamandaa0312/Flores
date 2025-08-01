🌙 Descrição
Flores Brilhantes é uma animação artística criada inteiramente com CSS que mostra flores luminosas em um ambiente noturno. Este projeto demonstra técnicas avançadas de:

✨ Efeitos de iluminação e brilho com CSS

🎨 Gradientes complexos e sobreposições

🌿 Animações fluidas de plantas e flores

🌌 Fundo estelar com efeitos de profundidade

🚀 Recursos
3 Flores Principais com animações independentes

Sistema de Folhagem com dezenas de elementos animados

Efeitos de Luz que simulam partículas luminosas

Crescimento Progressivo das plantas (animação sequencial)

Design Responsivo que se adapta a diferentes tamanhos de tela

🛠️ Tecnologias
HTML5 semântico

CSS3 puro (sem JavaScript para as animações principais)

Animações CSS com @keyframes

Variáveis CSS para controle centralizado

Efeitos de filtro e blend modes

🌟 Destaques Técnicos
css
/* Exemplo de animação complexa */
@keyframes blooming-leaf-right {
  0% {
    transform-origin: left;
    transform: rotate(70deg) rotateY(30deg) scale(0);
  }
}

/* Efeito de luz noturna */
.flower__light {
  background-color: #fffb00;
  filter: blur(0.2vmin);
  animation: light-ans 4s linear infinite backwards;
}
📥 Como Usar
Clone o repositório:

bash
git clone https://github.com/seu-usuario/flores-brilhantes.git
Abra o arquivo Flores.html no navegador

Aproveite o espetáculo visual!

🎨 Personalização
Você pode facilmente modificar as cores principais editando as variáveis CSS:

css
:root {
  --dark-color: #000; /* Cor de fundo */
  --fl-speed: 0.8s; /* Velocidade das animações */
}
