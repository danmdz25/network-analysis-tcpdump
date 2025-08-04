
# 📡 Análise Básica de Tráfego de Rede com `tcpdump`
*(Scroll down for English version)*

Este repositório documenta uma atividade prática de **captura e análise de pacotes de rede** utilizando a ferramenta de linha de comando `tcpdump`. O objetivo é demonstrar habilidades fundamentais como:

- 🧩 Identificação de interfaces de rede  
- 🎯 Captura de tráfego ao vivo  
- 💾 Salvamento de capturas em arquivo  
- 🔍 Filtragem e análise de dados para investigação

---

## 🧪 Tarefa 1: Identificar Interfaces de Rede

### 🔹 Comando 1: `ifconfig`

Lista todas as interfaces de rede ativas no sistema, junto com suas configurações:

```bash
sudo ifconfig
```

📷 **Captura de Tela da Saída**
<img width="945" height="291" alt="image" src="https://github.com/user-attachments/assets/3e08e905-7fe1-4ac5-86d0-67cee255aeab" />


#### 🔎 Análise:
- `eth0`: Interface Ethernet (cabo), principal conexão com a rede externa.  
- `lo`: Interface loopback (`127.0.0.1`), usada para comunicação interna do sistema.

---

### 🔹 Comando 2: `tcpdump -D`

Lista as interfaces disponíveis para captura de pacotes:

```bash
sudo tcpdump -D
```

📷 **Captura de Tela da Saída**
<img width="945" height="175" alt="image" src="https://github.com/user-attachments/assets/d133a17a-5910-40d7-9759-897fd7b09de6" />


---

## 🧪 Tarefa 2: Inspecionar Tráfego de Rede ao Vivo

Captura de 5 pacotes na interface `eth0` para inspecionar o tráfego em tempo real:

```bash
sudo tcpdump -i eth0 -v -c5
```

**Explicação dos parâmetros**:
- `-i eth0`: Especifica a interface.
- `-v`: Saída verbosa.
- `-c5`: Limita a captura a 5 pacotes.

📷 **Captura de Tela da Saída**
<img width="944" height="379" alt="image" src="https://github.com/user-attachments/assets/74ba754e-c28b-4c94-a0a3-99297f6bce24" />


---

## 🧪 Tarefa 3: Capturar e Salvar Tráfego em Arquivo

Captura de tráfego HTTP (porta 80) e salvamento em arquivo `.pcap`:

### 🔹 Comando de Captura:

```bash
sudo tcpdump -i eth0 -nn -c9 port 80 -w capture.pcap &
```

**Explicação dos parâmetros**:
- `-nn`: Evita resolução de nomes.
- `port 80`: Captura apenas tráfego HTTP.
- `-w capture.pcap`: Salva no arquivo `capture.pcap`.
- `&`: Executa em segundo plano.

### 🔹 Comando para Gerar Tráfego:

```bash
curl opensource.google.com
```

### 🔹 Verificação do Arquivo:

```bash
ls -l capture.pcap
```

📷 **Captura de Tela da Tarefa**
<img width="945" height="314" alt="image" src="https://github.com/user-attachments/assets/c26262a9-7478-4d8b-8fb7-5a2b4a3f2237" />



---

## 🧪 Tarefa 4: Filtrar e Ler os Dados Capturados

### 🔹 Leitura Verbosa:

```bash
sudo tcpdump -nn -r capture.pcap -v
```

- `-r`: Lê a partir do arquivo.

📷 **Captura de Tela da Saída**

---

### 🔹 Leitura com Saída em Hexadecimal e ASCII:

```bash
sudo tcpdump -nn -r capture.pcap -X
```

- `-X`: Exibe conteúdo bruto dos pacotes (hex + ASCII)

📷 **Captura de Tela da Saída**
<img width="945" height="927" alt="image" src="https://github.com/user-attachments/assets/bd29ac49-ce6d-44b3-b193-495bbdb0cce8" />


#### 🔎 Análise:
A opção `-X` é fundamental para **análises forenses e de malware**, permitindo visualizar o **payload bruto** dos pacotes e identificar **strings suspeitas** ou **assinaturas maliciosas**.

---

## ✅ Conclusão

Esta atividade prática consolidou o entendimento sobre o uso do `tcpdump` no fluxo essencial de um analista de segurança:

1. Identificar interfaces  
2. Capturar pacotes ao vivo  
3. Armazenar em arquivos  
4. Ler e analisar o tráfego

O domínio dessas técnicas é essencial para **resposta a incidentes** e **investigação de ameaças** em ambientes reais.

---

---

# 🇺🇸 Basic Network Traffic Analysis with `tcpdump`

This repository documents a hands-on activity involving network packet capture and analysis using the `tcpdump` command-line tool. The goal is to demonstrate core skills such as:

- 🧩 Identifying network interfaces  
- 🎯 Capturing live traffic  
- 💾 Saving captures to file  
- 🔍 Filtering and analyzing for investigation

---

## 🧪 Task 1: Identify Network Interfaces

### 🔹 Command 1: `ifconfig`

Lists all active interfaces with their configurations:

```bash
sudo ifconfig
```

📷 **Output Screenshot**

#### 🔎 Analysis:
- `eth0`: Main Ethernet interface.  
- `lo`: Loopback for internal communications.

---

### 🔹 Command 2: `tcpdump -D`

Lists interfaces available for `tcpdump` to capture:

```bash
sudo tcpdump -D
```

📷 **Output Screenshot**
<img width="945" height="291" alt="image" src="https://github.com/user-attachments/assets/3e08e905-7fe1-4ac5-86d0-67cee255aeab" />

---

## 🧪 Task 2: Inspect Live Network Traffic

Quick capture of 5 packets from the `eth0` interface:

```bash
sudo tcpdump -i eth0 -v -c5
```

📷 **Output Screenshot**
<img width="945" height="175" alt="image" src="https://github.com/user-attachments/assets/d133a17a-5910-40d7-9759-897fd7b09de6" />
---

## 🧪 Task 3: Capture and Save Network Traffic to File

### 🔹 Capture Command:

```bash
sudo tcpdump -i eth0 -nn -c9 port 80 -w capture.pcap &
```

### 🔹 Traffic Generation:

```bash
curl opensource.google.com
```

### 🔹 File Check:

```bash
ls -l capture.pcap
```

📷 **Task Screenshot**
<img width="945" height="314" alt="image" src="https://github.com/user-attachments/assets/c26262a9-7478-4d8b-8fb7-5a2b4a3f2237" />

---

## 🧪 Task 4: Filter and Read Captured Data

### 🔹 Verbose Read:

```bash
sudo tcpdump -nn -r capture.pcap -v
```

📷 **Output Screenshot**
<img width="945" height="927" alt="image" src="https://github.com/user-attachments/assets/bd29ac49-ce6d-44b3-b193-495bbdb0cce8" />

---

### 🔹 Hex and ASCII Output:

```bash
sudo tcpdump -nn -r capture.pcap -X
```

📷 **Output Screenshot**

#### 🔎 Analysis:
The `-X` option is vital for **forensics and malware investigation**, allowing the raw payload inspection to detect **anomalies, strings**, or **malicious signatures**.

---

## ✅ Conclusion

This practical activity helped reinforce key `tcpdump` workflows:

- Interface discovery  
- Packet capture  
- Saving to `.pcap`  
- Reading and analyzing

These skills are essential in **incident response** and **real-world threat hunting** scenarios.
