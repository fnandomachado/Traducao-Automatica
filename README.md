# Tradução Automática (Seção 9.5 do *Dive into Deep Learning*)

## 📌 Objetivo

Implementar a seção **9.5 — Tradução Automática e Conjunto de Dados** do livro *Dive into Deep Learning*, cobrindo as etapas de:

1. Download e pré-processamento do dataset **Tatoeba (Inglês–Francês)**;
2. Tokenização e construção de vocabulários;
3. Preparação dos dados em minibatches;
4. Treinamento de um modelo **Seq2Seq com GRU** minimalista;
5. Resposta às questões da subseção **9.5.7** do livro.

---

## 🔹 Etapa 1 — Download do dataset

O dataset `fra-eng` foi baixado e as primeiras linhas do arquivo são:

```
Go.	Va !
Hi.	Salut !
Run!	Cours !
Run!	Courez !
Who?	Qui ?
Wow!	Ça alors !
Fire!	Au feu !
Help!	À l'aide !
Jump.	Saute.
Stop!	Ça suffit !
Stop!	Stop !
Stop!	Arrête-toi !
Wait!	Attends !
Wait!	Attendez
```

---

## 🔹 Etapa 2 — Pré-processamento

Após aplicar normalização (minúsculas, substituição de espaços especiais e inserção de espaço antes da pontuação), obtemos:

```
go .	va !
hi .	salut !
run !	cours !
run !	courez !
who ?	qui ?
wow !	ça alors !
fire !	au feu !
help !	à l'aide !
jump .	saute .
stop !	ça suffit !
stop !	stop !
stop !	arrête-toi !
wait !	attends !
```

---

## 🔹 Etapa 3 — Tokenização

Aplicando a tokenização em nível de **palavra/pontuação**, os pares iniciais ficam assim:

```
[['go', '.'], ['hi', '.'], ['run', '!']]
[['va', '!'], ['salut', '!'], ['cours', '!']]
```

---

## 🔹 Etapa 4 — Vocabulário

O tamanho dos vocabulários (com `min_freq=2` e tokens reservados `<pad>, <bos>, <eos>`) foi:

```
Inglês (src_vocab): 184
Francês (tgt_vocab): 201
```

---

## 🔹 Etapa 5 — Minibatches

Um exemplo de minibatch com `batch_size=2` e `num_steps=8`:

```
X: tensor([[ 77,  28,   5,   3,   1,   1,   1,   1],
           [  9, 146,  10,   3,   1,   1,   1,   1]])
valid lengths for X: tensor([4, 4])

Y: tensor([[  0,   5,   3,   1,   1,   1,   1,   1],
           [  9,  53, 176,  10,   3,   1,   1,   1]])
valid lengths for Y: tensor([3, 5])
```

---

## 🔹 Etapa 6 — Treinamento do modelo

Um **Seq2Seq simples com GRU** foi implementado. O treinamento foi executado em uma época curta apenas para validação da pipeline, com `loss` médio decrescente.

---

## 📖 Questões da seção 9.5.7

### 1) **“Tente valores diferentes do argumento `num_examples` na função `load_data_nmt`. Como isso afeta os tamanhos do vocabulário do idioma de origem e do idioma de destino?”**

**Resposta:**
Conforme aumentamos o número de exemplos (`num_examples`), podemos verificar o **crescimento** que os tamanhos dos vocabulários. Isso ocorre porque mais frases expõem **novos tokens**.

No entanto, como tokens com frequência menor que 2 são substituídos por `<unk>`, esse crescimento tende a **saturar** em determinado momento.

👉 Resultado observado (exemplo):

| num\_examples | src\_vocab | tgt\_vocab |
| ------------- | ---------- | ---------- |
| 100           | 75         | 83         |
| 300           | 121        | 145        |
| 600           | 184        | 201        |
| 1000          | 259        | 305        |

Portanto, o crescimento é **monotônico não decrescente**, mas com limite imposto pela fusão de tokens raros em `<unk>`.

---

### 2) **“O texto em alguns idiomas, como chinês e japonês, não tem indicadores de limite de palavras (por exemplo, espaço). A tokenização em nível de palavra ainda é uma boa ideia para esses casos? Por que ou por que não?”**

**Resposta:**
Não é adequado usar somente a tokenização por espaço nesses idiomas, pois **não existem separadores explícitos** entre palavras. Isso levaria a vocabulários **muito grandes**, com muitas formas raras e aprendizagem prejudicada.

Alternativas melhores:

* **Subword tokenization** (ex.: BPE, SentencePiece), que equilibra vocabulário e cobertura;
* **Tokenização em nível de caracteres ou morfemas**, dependendo do objetivo.

📚 **Referências:**

* *Dive into Deep Learning*, seção 9.5
* Sennrich, Haddow, Birch (2016) — *Neural Machine Translation of Rare Words with Subword Units*
* Kudo & Richardson (2018) — *SentencePiece: A simple and language independent subword tokenizer and detokenizer*
