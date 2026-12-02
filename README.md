# 🔊 Sons que Guiam — TatuAI

> Sistema vestível de pulso que reconhece sons de emergência com IA embarcada (TinyML) e os converte em alertas visuais e táteis para pessoas com surdez.

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![TinyML](https://img.shields.io/badge/TinyML-Edge%20Impulse-blue)
![ESP32](https://img.shields.io/badge/hardware-ESP32-green)

## 📌 O problema

Sirenes, alarmes e avisos de emergência são, em sua maioria, sinais sonoros. Para pessoas com surdez total, isso é uma barreira de acessibilidade e de segurança.

## 💡 A solução

O **Sons que Guiam** é um dispositivo vestível de pulso que:

1. capta o som do ambiente com um microfone digital;
2. classifica o som **localmente**, no próprio dispositivo, **sem internet**;
3. aciona alertas **não auditivos**: LED RGB com código de cores e vibração.

É um exemplo de **substituição sensorial**: a informação sonora vira estímulo visual e tátil.

## ⚙️ Como funciona

Microfone INMP441 (I2S) → ESP32 → rede neural densa (MLP) do Edge Impulse → LED RGB + motor de vibração

O sistema foi concebido para reconhecer quatro categorias: **sirene, alarme de incêndio, aviso de emergência e ruído de fundo**. Um filtro de energia (medida RMS e limiar adaptativo de ruído) ajuda a evitar alertas em sinais de baixa intensidade.

Requisito de projeto: tempo de resposta de até **2,3 s**.

## 📊 Resultados preliminares

Validação computacional com **Random Forest** e **13 coeficientes MFCC**, em 600 áudios do dataset [sireNNet](https://doi.org/10.17632/j4ydzzv4kb.1) (200 por classe), com divisão 80% treino / 20% teste.

| Classe | Precisão | Sensibilidade | F1-Score |
| --- | --- | --- | --- |
| Ambulância | 0,97 | 0,90 | 0,94 |
| Bombeiros | 0,91 | 0,97 | 0,94 |
| Tráfego urbano | 1,00 | 1,00 | 1,00 |

- **Acurácia global: 95,83%**
- **Latência (MFCC + inferência) no notebook de testes: menos de 140 ms**, o que dá uma estimativa de 2,14 s com a janela de 2 s.

> ⚠️ Estes números vêm do experimento no notebook, e não do firmware no ESP32. A validação no hardware embarcado é uma etapa futura. Detalhes e limitações em [docs/modelo.md](docs/modelo.md).

## 🔧 Status do protótipo

| Componente | Status |
| --- | --- |
| ESP32 + microfone INMP441 (I2S) | ✅ Implementado |
| LED RGB (feedback visual) | ✅ Implementado |
| Motor vibratório (feedback tátil) | ✅ Integrado |
| Classificador MLP (Edge Impulse) no ESP32 | ✅ Integrado |
| Bateria Li-Po, TP4056, MT3608 e chave KCD11 | 🗓️ Planejado |

Lista completa em [docs/hardware.md](docs/hardware.md).

## 🧭 Próximas etapas

- [ ] Ampliar o corpus (alarme de incêndio, aviso de emergência e mais ruídos de fundo)
- [ ] Avaliar o firmware embarcado: desempenho, latência, falsos acionamentos e consumo de energia
- [ ] Testes de estresse com ruído branco e tráfego urbano
- [ ] Avaliar o feedback por vibração (padrões por urgência e conforto do usuário)
- [ ] Testes de usabilidade com a comunidade surda (escala SUS), após aprovação do Comitê de Ética

## 🛠️ Tecnologias

Python • Random Forest • MFCC • Edge Impulse • TinyML • ESP32 • I2S

## 📄 Artigo

OLIVEIRA, I. P. S.; SOUSA, F. A. C.; COSTA, C. M. V.; LOPES, S. C. S.; SILVA NETO, O. P. **Sons que Guiam: proposta de sistema vestível para detecção de sons de emergência em pessoas com surdez.** X Congresso Internacional de Gestão e Tecnologias (COINTER PDVGT 2026).
DOI: [10.31692/2596-0857.XCOINTERPDVGT.0062](https://doi.org/10.31692/2596-0857.XCOINTERPDVGT.0062)

> O artigo descreve o estado do protótipo na data de sua submissão. Este repositório reflete o estado mais recente.

## 👥 Equipe TatuAI

- Izadora Pamella Silva Oliveira
- Francisco Alexandro Conceição Sousa
- Clara Mikaelly Veras da Costa
- Shara Cristtina Sousa Lopes
- Otílio Paulo da Silva Neto (IFPI) orientador

Projeto desenvolvido no Instituto Federal do Piauí (IFPI) – Campus Teresina Central.

## 📚 Documentação

- [Hardware e componentes](docs/hardware.md)
- [Modelo de IA e resultados](docs/modelo.md)
