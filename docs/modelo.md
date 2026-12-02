# Modelo de IA e resultados

## Duas etapas de desenvolvimento

1. **Avaliação computacional preliminar:** MFCC + Random Forest em notebook, para verificar se as características acústicas separam bem as classes.
2. **Implementação embarcada:** rede neural densa (MLP) exportada pelo **Edge Impulse** e executada no **ESP32**, com áudio capturado pelo INMP441 (I2S) e sinalização por LED RGB e motor de vibração.

## Experimento preliminar (Random Forest)

| Item | Valor |
| --- | --- |
| Dataset | sireNNet (Shah e Singh, 2023) |
| Amostras | 600 arquivos .wav (200 por classe: ambulância, bombeiros e tráfego urbano) |
| Áudio | Clipes de 2 s a 16 kHz |
| Características | 13 coeficientes MFCC (média temporal por amostra) |
| Classificador | Random Forest, 100 estimadores |
| Divisão | 80% treino / 20% teste (120 amostras de teste) |
| Ambiente | Notebook Samsung NP550XDA-KF1BR, Intel Core i5-1135G7, 8 GB de RAM, Pop!_OS 22.04 LTS |

## Resultados

| Classe | Precisão | Sensibilidade | F1-Score | Suporte |
| --- | --- | --- | --- | --- |
| Ambulância | 0,97 | 0,90 | 0,94 | 40 |
| Bombeiros | 0,91 | 0,97 | 0,94 | 40 |
| Tráfego | 1,00 | 1,00 | 1,00 | 40 |
| Média ponderada | 0,96 | 0,96 | 0,96 | 120 |

Acurácia global: **95,83%**.

Matriz de confusão (linhas = classe real, colunas = classe prevista):

| Real \ Previsto | Ambulância | Bombeiros | Tráfego |
| --- | --- | --- | --- |
| Ambulância | 36 | 4 | 0 |
| Bombeiros | 1 | 39 | 0 |
| Tráfego | 0 | 0 | 40 |

A única confusão ocorre entre ambulância e bombeiros, o que pode estar ligado à semelhança acústica das sirenes. Mesmo errando o tipo, o sistema continua reconhecendo um evento de emergência e gera o alerta. O tráfego foi classificado sem erros.

## Latência

Extração de MFCC + inferência no notebook: **menos de 140 ms**. Somada à janela de 2,0 s, resulta em uma estimativa de **2,14 s**, dentro do requisito de 2,3 s. Esse valor **não** representa a latência do firmware no ESP32, que será medida em etapa futura.

## Mapeamento entre classes do experimento e categorias do sistema

| Classe do experimento | Categoria funcional |
| --- | --- |
| Ambulância, Bombeiros | Sirene |
| Tráfego urbano | Ruído de fundo |
| (ainda não incluída) | Alarme de incêndio |
| (ainda não incluída) | Aviso de emergência |

Corpus completo planejado: 1.500 amostras, com ruído de fundo sobrerrepresentado (40%) para reduzir falsos alarmes.

| Classe | Amostras | Proporção | Justificativa |
| --- | --- | --- | --- |
| Ruído de fundo | 600 | 40% | Sobrerrepresentado para reduzir falsos alarmes |
| Sirene | 300 | 20% | Evento crítico com padrão tonal bem definido |
| Alarme de incêndio | 300 | 20% | Evento crítico de alta prioridade |
| Aviso de emergência | 300 | 20% | Sinal baseado em fala, com maior variabilidade acústica
