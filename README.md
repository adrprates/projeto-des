# 🔒 Algoritmo de Cifragem DES em Python

Este projeto é uma **implementação do zero** do algoritmo de criptografia **DES (Data Encryption Standard)** em Python, sem o uso de bibliotecas externas. Foi desenvolvido como parte de um trabalho acadêmico com o objetivo de demonstrar o funcionamento interno de um algoritmo de cifragem de blocos.

---

### 📖 O que é o DES?

O DES é um algoritmo de cifragem simétrica de blocos que trabalha com:

* **Chaves de 56 bits**: Representadas aqui como uma string de 8 caracteres.
* **Mensagens em blocos de 64 bits** (8 bytes).

Ele segue a **estrutura de Feistel**, dividindo o bloco em duas metades (esquerda e direita) e processando-o por **16 rodadas**. Cada rodada executa as seguintes etapas:

* Expansão da metade direita.
* XOR com a subchave da rodada.
* Substituição via S-Boxes.
* Permutação.

A **decifragem** é feita aplicando o mesmo algoritmo, mas usando as subchaves em ordem inversa.

---

### 📂 Estrutura do Projeto

O projeto é composto por um único arquivo:

* `des_algorithm.py` → Implementação completa do DES, incluindo:
    * Tabelas (IP, FP, E, P, PC1, PC2, S_BOXES).
    * Geração de subchaves.
    * Funções de cifragem e decifragem.
    * Menu de interação no terminal.

---

### ⚙️ Como o Código Funciona

O código foi organizado em funções que representam as etapas do DES:

#### 🔧 Utilidades
* `bits_de_bytes(data)` → Converte bytes em lista de bits.
* `bytes_de_bits(bits)` → Converte lista de bits de volta para bytes.
* `permutar(bits, tabela)` → Aplica uma permutação usando uma tabela.
* `rot_esq(lst, n)` → Faz uma rotação à esquerda em uma lista de bits.
* `xor(a, b)` → Faz o XOR entre duas listas de bits.

#### 🔑 Subchaves
* `gerar_subchaves(chave)` → Gera as 16 subchaves de 48 bits a partir da chave principal de 64 bits (56 efetivos).

#### 🔲 Função F
* `f(R, k)` → O núcleo do DES:
    * Expande 32 → 48 bits (tabela E).
    * Aplica XOR com a subchave.
    * Divide em blocos de 6 bits e passa pelas S-Boxes.
    * Permuta o resultado com a tabela P.

#### 🔁 Processamento do Bloco
* `processar(bloco, subchaves, decifrar=False)` → Executa as 16 rodadas da estrutura de Feistel em um bloco de 64 bits. Usa IP (permutação inicial) e FP (permutação final). Se `decifrar=True`, as subchaves são aplicadas na ordem inversa.

#### 🧩 Padding
* `pad(data)` → Aplica PKCS#7 para ajustar a mensagem ao tamanho múltiplo de 8 bytes.
* `unpad(data)` → Remove o padding no final da decifragem.

#### 🔐 Interface de Cifragem
* `cifrar(msg, chave)` → Divide a mensagem em blocos, aplica padding, processa cada bloco e retorna os bytes cifrados.
* `decifrar(cifrado, chave)` → Faz o inverso, aplicando as rodadas em ordem reversa e removendo o padding.

#### 🖥️ Interface com o Usuário
* `menu()` → Mostra as opções no terminal (cifrar, decifrar, sair).
* `main()` → Loop principal que gerencia entradas e chamadas de funções.

---

### ▶️ Como Executar

1.  Tenha o **Python 3** instalado.
2.  Salve o arquivo `des_algorithm.py` em uma pasta.
3.  No terminal, navegue até a pasta e execute:
    ```sh
    python des_algorithm.py
    ```
4.  Use o menu interativo:
    * Digite **`1`** → para cifrar uma mensagem.
    * Digite **`2`** → para decifrar um texto em HEX.
    * Digite **`3`** → para sair.

### 📌 Exemplo de Uso
    ```
    === DES EM PYTHON ===
    1 - Cifrar
    2 - Decifrar
    3 - Sair
    Opção: 1
    Chave (8 chars): segred0!
    Mensagem: mensagem
    Cifrado HEX: 85a90e4bd1c3a2ff
    ```

