# Guia de Diagnóstico de PCs - Goldentec H81 e Intel

Este repositório reúne informações úteis sobre placas-mãe, processadores e códigos de bipes da BIOS AMI.

---

## 🔊 Códigos de Bipes (BIOS AMI)

| Padrão de bipes | Significado |
|-----------------|-------------|
| 1 curto         | Inicialização normal (POST concluído) |
| 3 curtos        | Falha na memória RAM |
| 5 curtos        | Erro de CPU (processador não inicializou) |
| 8 curtos        | Erro na placa de vídeo |
| 10 curtos       | Erro de CMOS/BIOS (configuração corrompida ou bateria fraca) |
| 1 longo + 2 curtos | Erro de vídeo (placa de vídeo ou vídeo onboard) |

---

## 🔑 Gerações Intel e Chipsets

| Geração | Soquete | Chipsets comuns | Memória |
|---------|---------|-----------------|---------|
| 2ª (Sandy Bridge) | LGA 1155 | H61, H67, P67, Z68 | DDR3 1066/1333 |
| 3ª (Ivy Bridge)   | LGA 1155 | H61*, B75, H77, Z77 | DDR3 até 1600 (*com BIOS atualizada) |
| 4ª (Haswell)      | LGA 1150 | H81, B85, H87, Z87 | DDR3 |
| 6ª (Skylake)      | LGA 1151 | H110, B150, Z170 | DDR3L / DDR4 |
| 12ª (Alder Lake)  | LGA 1700 | H610, B660, Z690 | DDR4 / DDR5 |

---

## 🛠️ Soluções rápidas

- **3 bipes curtos** → Testar memória RAM (um módulo por vez).  
- **5 bipes curtos** → Verificar CPU (encaixe, cooler, BIOS).  
- **8 bipes curtos** → Conferir placa de vídeo (slot PCIe, cabos).  
- **10 bipes curtos** → Resetar BIOS / trocar bateria CR2032.  
