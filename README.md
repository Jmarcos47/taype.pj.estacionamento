# 🚗 Sistema de Estacionamento com TypeScript

Aplicação web desenvolvida em **TypeScript**, **HTML5** e **JavaScript** para o gerenciamento de entrada, tempo de permanência e saída de veículos em um pátio de estacionamento, com persistência de dados no `localStorage`.

## ✨ Funcionalidades

- **Cadastro de Veículos:** Registo de nome/modelo, placa e data/hora automática de entrada.
- **Armazenamento Local (`localStorage`):** Os dados permanecem guardados mesmo após atualizar ou fechar o navegador.
- **Cálculo de Permanência:** Calcula automaticamente o tempo total (em minutos e segundos) que o veículo permaneceu no pátio.
- **Encerramento de Estadia:** Remoção do veículo da lista com confirmação do tempo total de permanência.

## 🛠️ Tecnologias Utilizadas

- **TypeScript** (tipagem estática com interfaces e compilação via `tsc`)
- **HTML5** (estrutura da tabela e formulário de cadastro)
- **LocalStorage API** (persistência dos dados no navegador)

## 🚀 Como Executar o Projeto

1. Clone este repositório:
   ```bash
   git clone [https://github.com/Jmarcos47/taype.pj.estacionamento.git](https://github.com/Jmarcos47/taype.pj.estacionamento.git)
