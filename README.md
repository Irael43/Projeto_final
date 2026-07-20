# Manutenção Preditiva - Indústria 4.0

## 📌 Sobre o Projeto

Pipeline de Machine Learning para prever falhas em equipamentos industriais usando dados de sensores.

## 🎯 Problema

Prever quebras mecânicas em equipamentos para evitar paradas na linha de produção.

## 📊 Base de Dados

Fonte: [Google Drive](link_do_dataset)

## 🧠 Modelos Utilizados

- KNN (K-Nearest Neighbors)
- Árvore de Decisão

## 📈 Etapas do Pipeline

1. Análise Exploratória (EDA)
2. Limpeza e Tratamento de Dados
3. Feature Engineering
4. Divisão e Balanceamento (SMOTE)
5. Escalonamento (StandardScaler)
6. Ajuste de Parâmetros
7. Avaliação Final

## 🛠️ Tecnologias

- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn
- Imbalanced-learn

## 📁 Estrutura
manutencao-preditiva/
├── manutencao_preditiva.ipynb
├── README.md
├── requirements.txt
├── data/
│ └── manutencao_preditiva.csv
└── outputs/
└── graficos/

## 🚀 Como Executar

```bash
# Criar ambiente virtual
python -m venv venv

# Ativar (Windows)
venv\Scripts\activate

# Ativar (Mac/Linux)
source venv/bin/activate

# Instalar dependências
pip install -r requirements.txt

# Abrir o notebook
jupyter notebook manutencao_preditiva.ipynb

👨‍💻 Autor
[Israel Silva]

## 📝 PASSO 4: CRIAR O KANBAN.md

1. Dentro da pasta `planejamento/`, crie o arquivo `kanban.md`
2. Cole:

```markdown
# Kanban - Manutenção Preditiva

## ✅ Concluído
- [x] Criar estrutura do projeto
- [x] Baixar dataset
- [x] Criar README.md
- [x] Criar requirements.txt

## ⚙️ Em Andamento
- [ ] Desenvolver Notebook (Fase 1 a 7)

## 📋 Backlog
- [ ] Subir para o GitHub
- [ ] Gravar vídeo
- [ ] Entregar no AVA