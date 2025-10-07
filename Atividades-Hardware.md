# Hardware

# 🖥️ Componentes e Conceitos de Hardware

## ⚙️ Principais Componentes do PC
- **Processador (CPU)** → Unidade central de processamento  
- **Placa-mãe** → Onde todos os componentes se conectam  
- **Memória RAM (DDR)** → Memória volátil de acesso rápido  
- **Armazenamento**  
  - **SSD (SATA, NVMe/M.2)** – mais rápido  
  - **HD** – maior capacidade, mas mais lento  
- **Placa de vídeo (GPU)** → Responsável pelos gráficos  
- **Fonte (PSU)** → Converte energia para os componentes  
- **Gabinete (Case)** → Estrutura física  
- **Coolers (Air/Water)** → Dissipam o calor  
- **Fans/Ventoinhas** → Fazem circulação de ar  
- **Sistema Operacional** → Windows, Linux etc.  
- **Periféricos** → Mouse, teclado, monitor  

---

## ❄️ Refrigeração
- **Air cooler** → Usa ventoinha e dissipador  
- **Water cooler (hidrocooler)**  
  - Composto por **radiador + bomba + fans**  
  - Lacrado, com fluido de resfriamento  
- **Fluxo de ar**  
  - **Parte aberta do fan → puxa ar**  
  - **Parte fechada do fan → solta ar**  
  - Se tiver **“Reverse”**, funciona invertido  

---

## ⚡ Processadores – Intel x AMD
### AMD Ryzen
- **Séries**  
  - Ryzen 3 → entrada  
  - Ryzen 5 → intermediário  
  - Ryzen 7 → alto desempenho  
  - Ryzen 9 → trabalho pesado  
- **Gerações** → Ryzen 1000 até 9000  
  - AM4: Ryzen 1000–5000  
  - AM5: Ryzen 7000–9000 
 
## 🔠 Sufixos dos Processadores AMD Ryzen

| Sufixo | Significado | Descrição |
|:-------:|:-------------|:-----------|
| **X** | Alta performance | Versão com **maior clock** e melhor desempenho. |
| **G** | Gráficos integrados | Possui **GPU Radeon integrada**, dispensando placa de vídeo. |
| **F** | Sem gráficos integrados | Necessita de **placa de vídeo dedicada**. |
| **X3D** | Cache 3D ampliado | Ideal para **jogos**, com mais cache L3 (melhor desempenho em FPS). |
| **U** | Ultra low power | Projetado para **notebooks finos**, com menor consumo de energia. |
| **H** | Alto desempenho (notebooks) | Voltado para **notebooks gamer e profissionais**. |
| **HS** | Alto desempenho eficiente | Versão **otimizada** para equilibrar desempenho e consumo. |
| **HX** | Desempenho extremo | CPUs **desbloqueadas** para **overclock** em notebooks potentes. |
| **GE** | Baixo consumo com vídeo integrado | Versão **eficiente** com gráficos integrados. |
| **E** | Baixo consumo (desktop) | Ideal para **sistemas compactos e de baixo consumo**. |

---

### Intel Core

- **Família** → i3, i5, i7, i9 (1ª até 14ª geração)  
- **Ultra** → nova linha mais recente    
- **Soquetes**  
  - LGA 1200 → 10ª/11ª geração  
  - LGA 1700 → 12ª–14ª geração  
  - LGA 1851 → Ultra série 200  

## 🔠 Sufixos dos Processadores Intel

| Sufixo | Significado | Descrição |
|:-------:|:-------------|:-----------|
| **K** | Desbloqueado | Permite fazer **overclock** (aumentar o clock manualmente). |
| **F** | Sem gráficos integrados | Necessita de **placa de vídeo dedicada**. |
| **KF** | Desbloqueado + sem gráficos | Junta as características do **K** e do **F**. |
| **T** | Baixo consumo de energia | Versão mais **eficiente**, porém com menor desempenho. |
| **S** | Edição especial | Versão **limitada e otimizada** para desempenho. |
| **H** | Alto desempenho (notebooks) | Voltado para **notebooks gamer e profissionais**. |
| **HX** | Desempenho extremo (notebooks) | CPUs de **desktop adaptadas para laptops potentes**. |
| **P** | Sem vídeo integrado (gerações antigas) | Similar ao **F**, mas usado em gerações anteriores. |
| **U** | Ultra low power | Feito para **notebooks finos e leves**, prioriza bateria. |
| **G** | Gráficos integrados avançados | Possui **GPU mais potente** (ex: Intel Iris Xe). |
| **E** | Versão embarcada | Usado em **equipamentos industriais** e sistemas fixos. |


---

## 🔥 Overclock e Energia
- **Overclock** → aumenta GHz, mas gera calor e pode causar instabilidade  
  - Intel → apenas modelos **K** + placas-mãe específicas  
  - AMD → desbloqueado em quase todos intermediários para cima  
- **Undervoltage** → reduz tensão, menos calor/ruído  
- **TDP** → potência máxima de energia consumida pela CPU/GPU  
- **PBO (Precision Boost Overdrive – AMD)** → overclock automático  

---

## 📊 Desempenho
- **Cache** → memória interna da CPU (quanto maior, menor latência)  
- **Cores/Threads**  
  - 6C/12T → bom para jogos  
  - 8C/16T → ótimo para jogos e multitarefas  
  - Mais núcleos → melhor para trabalhos pesados  
- **FPS**  
  - **Média** → desempenho geral  
  - **1% low** → estabilidade mínima  
- **CPU Bound** → limite está no processador  
- **GPU Bound** → limite está na placa de vídeo  

---

## 🧩 Tecnologias e Fabricação
- **Transistores** → “neurônios digitais” dos chips  
- Quanto **menor** o transistor → **menos calor e energia**  
- **Escala**  
  - 1 nm = 0,0000001 mm  
  - Chips modernos → 20 Å (0,2 nm)  
- **IPC (Instruções por Ciclo)** → eficiência da CPU  
- **TSMC** → principal fabricante de chips (Taiwan)  
- **IHS (Integrated Heat Spreader)** → tampa metálica sobre a CPU  

---

# 🔬 Conceitos Técnicos de Hardware

## ⚡ Transistores e Circuitos
- **Transistor PNP/PNPM** → funcionam como "neurônios digitais"  
- **Circuito integrado (CI)** → conjunto de transistores e componentes em um chip  
- **Problema** → quanto mais energia consome, mais calor gera  
- **Escala**  
  - 1 nanômetro = 0,0000001 mm  
  - 20 Ångstrons ≈ 0,2 nm → medida usada em chips modernos  
- Quanto **menor o transistor** → **menos calor e energia consumida**

---

## 🧮 Processamento
- **IPC (Instruções por Ciclo)** → eficiência de um processador em cada ciclo de clock  
- **TDP (Thermal Design Power)** → medida de consumo energético + calor máximo que a CPU/GPU dissipa  
- **PBO (Precision Boost Overdrive – AMD)** → recurso de overclock automático  
- **Stock** → estado original de fábrica (sem overclock ou modificações)  
- **IHS (Integrated Heat Spreader)** → tampa metálica que cobre o processador para dissipar calor

---

## 🏭 Indústria de Chips
- **TSMC** → maior fabricante de semicondutores (Taiwan)    

---

## ⚡ Eletricidade Básica
- **Corrente elétrica** → medida em **Amperes (A)**  

---

## 🎮 Desempenho em Jogos
- **FPS (Frames por Segundo)**  
  - **Média** → número médio de quadros renderizados  
  - **1% low** → estabilidade mínima (quando o jogo "engasga")  
- **CPU Bound** → limitação de desempenho causada pelo processador  
- **GPU Bound** → limitação de desempenho causada pela placa de vídeo  

---

## 🏆 Exemplos de Processadores
- **Ryzen 5 9600X** → processador recente da AMD  
- **Ryzen 7 5800X3D / 7600X3D / 9600X3D** → versões com cache 3D (ótimas para jogos, mas raras no Brasil em alguns modelos)  

---

## 📺 Canais para Estudo
- **Peperaio Hardware**  
- **Lockgamer**

---

## 🌫Fluidez

- acima de 60 FPS está bom.
- abaixo de 60 FPS é considerado "Lagado" - Travado, não sai um jogo tão liso.

---

# 📚 Atividades

<img width="1083" height="1083" alt="placamaeasusprime810" src="https://github.com/user-attachments/assets/4f7fd665-5153-491c-bbc5-7b2e19c0f256" />

![Placa-Mãe MSI Pro A620M-E-Aula](https://github.com/user-attachments/assets/6cda946c-5048-405f-8c11-3e1e8363ae8d)

<img width="2400" height="2400" alt="B860" src="https://github.com/user-attachments/assets/3af2f756-e18b-4dea-9cd2-fb6b97f867f2" />

<img width="1200" height="1200" alt="placa-mae-asus-rog-strix-z890-e-gaming-wifi-chipset-z890-intel-lga-1851-atx-ddr5_217043 jpg12" src="https://github.com/user-attachments/assets/c3d0957e-3750-498a-bbb5-cb483e6e4134" />
