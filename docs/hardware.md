# Hardware e componentes

Dispositivo vestível de pulso com microfone, processamento local e feedback visual e háptico.

| Componente | Status | Função |
| --- | --- | --- |
| RP2040 Connect | Concepção inicial | Plataforma avaliada na especificação inicial, com microfone embutido |
| ESP32 + microfone digital I2S (INMP441) | Implementação atual | Unidade central: captura de áudio digital e inferência embarcada |
| Motor vibratório flat | Implementação atual | Feedback tátil para sinalização háptica |
| LED RGB | Implementação atual | Feedback visual que indica o tipo de alerta detectado |
| Bateria Li-Po 3,7 V (500 mAh) | Planejado | Alimentação portátil da versão vestível |
| Módulo TP4056 | Planejado | Recarga por USB |
| Conversor step-up MT3608 | Planejado | Tensão estável para os atuadores |
| Chave KCD11 | Planejado | Acionamento manual do circuito |

## Por que ESP32 e não RP2040 Connect?

A concepção inicial previa o RP2040 Connect. Durante o desenvolvimento, optou-se pelo ESP32 pela disponibilidade dos componentes e pela possibilidade de integrar um microfone digital externo (INMP441) por interface I2S, preservando a classificação local e os alertas não auditivos.

## Feedback ao usuário

**Visual:** LEDs coloridos, com uma cor por categoria de som. Eventos críticos usam cores chamativas (como vermelho) e notificações de menor urgência usam cores mais suaves (como azul ou verde). Intensidade e padrão de piscagem também podem indicar prioridade.

**Tátil:** padrões de vibração definidos por urgência e características do som. Sons críticos, como sirenes e alarmes de incêndio, têm vibração mais intensa, mais frequente e com menor intervalo entre pulsos. Sons informativos têm padrões mais suaves e espaçados. A personalização conforme a sensibilidade do usuário também está prevista.

## Energia

A autonomia é um requisito de projeto. Como estratégia, o artigo cita o *duty cycling* (alternar entre estados ativo e de baixa potência). Na implementação embarcada, o filtro de energia usa o valor RMS do sinal e um limiar adaptativo de ruído ambiente.
