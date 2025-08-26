# ULA de 8 bits (Verilog)

> Desenvolvimento de uma Unidade Lógica e Aritmética (ULA) de 8 bits em **Verilog**, com **testbench** e simulação via **Icarus Verilog** + **GTKWave**.

![HDL](https://img.shields.io/badge/HDL-Verilog-informational)
![Simulação](https://img.shields.io/badge/simula%C3%A7%C3%A3o-Icarus%20Verilog-blue)
![Ondas](https://img.shields.io/badge/visualiza%C3%A7%C3%A3o-GTKWave-blueviolet)

---

## ✨ Visão geral

Esta ULA implementa operações aritméticas e lógicas fundamentais sobre palavras de **8 bits**, organizada de forma modular (portas lógicas, somadores/subtratores, comparadores, registradores, etc.).  
O projeto acompanha **testbench** (`ULA_tb.v`) e **artefatos de simulação** (`.vvp`, `.vcd`) para facilitar a validação e a inspeção de sinais.

---

## 🗂️ Estrutura do repositório

├── AND.v

├── OR.v

├── XOR.v

├── XNOR.v

├── comparador.v

├── decodificador.v

├── meio_somador.v

├── somador_completo.v

├── somador_completo_4bits.v

├── somador.v

├── meio_subtrator.v

├── subtrator_completo.v

├── subtrator.v

├── multiplicador.v

├── reg_8_bit.v

├── tristate.v

├── FF_d.v

├── FF_JK.v

├── ULA.v # Top-level da ULA (8 bits)

├── ULA_tb.v # Testbench

├── ULA_tb.vvp # Binário gerado pelo Icarus (exemplo/artefato)

└── ULA_tb.vcd # Ondas de simulação (exemplo/artefato)

**Principais módulos**

- **Lógicos:** `AND`, `OR`, `XOR`, `XNOR`
- **Aritméticos:** `meio_somador`, `somador_completo`, `somador_completo_4bits`, `somador`, `meio_subtrator`, `subtrator_completo`, `subtrator`, `multiplicador`
- **Controle/apoio:** `comparador`, `decodificador`, `tristate`, `reg_8_bit`, `FF_d`, `FF_JK`
- **Top-level:** `ULA.v` (integra as operações)
- **Teste:** `ULA_tb.v` (gera estímulos e coleta sinais)

---

## 🧰 Pré-requisitos

- [Icarus Verilog](http://iverilog.icarus.com/) (`iverilog`, `vvp`)
- [GTKWave](http://gtkwave.sourceforge.net/) (para visualizar o `.vcd`)

---

## ▶️ Como simular

No diretório do projeto:

# 1) Compila o testbench e os módulos
  iverilog -o ULA_tb.vvp ULA_tb.v ULA.v AND.v OR.v XOR.v XNOR.v 
  
  comparador.v decodificador.v meio_somador.v somador_completo.v 
  
  somador_completo_4bits.v somador.v meio_subtrator.v subtrator_completo.v 
  
  subtrator.v multiplicador.v reg_8_bit.v tristate.v FF_d.v FF_JK.v

# 2) Executa a simulação (gera/atualiza o arquivo de ondas .vcd)
vvp ULA_tb.vvp

# 3) Abre as ondas no GTKWave
gtkwave ULA_tb.vcd
