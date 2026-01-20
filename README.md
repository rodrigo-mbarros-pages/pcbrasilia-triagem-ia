Aula 2 – IA & Machine Learning Aplicado à Segurança Pública
IBMEC 
Exercicio Streamlit

Guia Prático – Construindo uma Aplicação Web de Triagem Inteligente com Machine Learning + Mini‑RAG usando Streamlit e GitHub
Objetivo da Aula
Nesta atividade prática, os alunos irão construir, versionar e publicar uma aplicação web de Inteligência Artificial para triagem de ocorrências da Polícia Civil de Brasília, utilizando Machine Learning, uma base de conhecimento (Mini‑RAG), GitHub e Streamlit Cloud.
Arquitetura da Solução
Usuário → Streamlit Web App → Modelo de Machine Learning → Mini‑RAG (Base de Conhecimento) → Resposta Inteligente

GitHub armazena o código | Streamlit executa o app na nuvem
1. Criando o Repositório no GitHub
1. Acesse https://github.com
2. Clique em New Repository
3. Nome: pcbrasilia-triagem-ia
4. Marque Public
5. Clique em Create repository
2. Estrutura do Projeto
Crie os arquivos no repositório:
- app.py  → código principal do Streamlit
- requirements.txt → dependências do projeto
- README.md → explicação do projeto
3. Conteúdo do requirements.txt
streamlit
pandas
numpy
scikit-learn

4. Conteúdo do app.py (Aplicação Streamlit) - colado no arquivo app.py

5. Subindo o Projeto no Streamlit Cloud
1. Acesse https://share.streamlit.io
2. Clique em Deploy an app
3. Conecte sua conta do GitHub
4. Selecione o repositório pcbrasilia-triagem-ia
5. Branch: main
6. Main file path: app.py
7. Clique em Deploy
6. Resultado Final
Você terá um Web App funcional com:
- Classificação automática de prioridade (Machine Learning)
- Assistente inteligente com Mini‑RAG
- Aplicação prática para Segurança Pública

Reflexão Didática
Este projeto demonstra como IA pode apoiar a tomada de decisão, aumentar eficiência operacional e transformar serviços públicos.




Prof. Fabiano Miranda
