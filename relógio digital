 {
  // Define o tamanho da tela
  createCanvas(400, 200);
  textAlign(CENTER, CENTER);
  textSize(48);
  noLoop(); // Faz com que o desenho só seja atualizado uma vez
}

function draw() {
  // Preenche o fundo com cor
  background(40);

  // Obtém a hora, minuto e segundo
  let horas = nf(hour(), 2, 0); // Formata com 2 dígitos
  let minutos = nf(minute(), 2, 0); // Formata com 2 dígitos
  let segundos = nf(second(), 2, 0); // Formata com 2 dígitos

  // Monta o formato da hora
  let horaAtual = horas + ':' + minutos + ':' + segundos;

  // Define a cor do texto
  fill(255);
  text(horaAtual, width / 2, height / 2); // Exibe a hora centralizada
}

function mousePressed() {
  loop(); // Inicia o loop de atualização do relógio
}
