# Projeto Trena Ultrassonica

## Proposta

<div style="text-align: justify">
   A proposta do projeto é desenvolver uma trena digital a partir de ultrassons permitindo medidas nem necessidade de toque e mais precisão. A proposta é fazer o controle das medições com um microcontrolador ESP32. A demonstração inicial das medições será realizada a partir de um display conectado ao microcontrolador e posteriormente será implementado uma rede MQTT para conexão do medidor a um aplicativo. Além da leitura e registro de valores, a proposta é realizar um ajuste via software do sistema. 
</div>

## Diagrama de blocos do sistema

   O diagrama de blocos demonstrado na figura abaixo apresenta as subetapas e o relacionamento entre as mesmas do projeto proposto.

![Diagrama](C:/Users/jgh88/Downloads/draw.jpg)

## Cronograma

   O cronograma de desenvolvimento do projeto foi baseado no calendário da disciplina e considerou o tempo necessário para o desenvolvimento de cada etapa.

| Tarefas/Semanas    | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|--------------------|---|---|---|---|---|---|---|---|
| Circuito RX e TX   | x | x | x | x |   |   |   |   |
| Firmware ESP32     |   | x | x | x |   |   |   |   |
| Implementação MQTT |   |   |   | x | x |   |   |   |
| Implementação App  |   |   |   |   | x | x |   |   |
| Testes e Medidas   |   |   |   |   | x | x | x |   |
| Relatório          |   |   |   |   |   |   |   | x |