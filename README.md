📚 Sistema de Matrícula – CRUD em Django
🚀 Tecnologias utilizadas

Python 3.13+

Django 5.x

Bootstrap 5 (para estilização dos templates)

📌 Funcionalidades

Cadastro de alunos

Listagem de alunos com status (Ativo/Inativo) e turno colorido

Visualização detalhada das informações do aluno

Edição de dados do aluno

Exclusão de aluno com confirmação

🛠️ Estrutura de Dados do Aluno

Cada aluno possui:

Informações pessoais: Nome, CPF, RG, Data de Nascimento, Sexo

Contato: E-mail, Telefone, Telefone de emergência

Endereço: CEP, Endereço, Número, Complemento, Bairro, Cidade, UF

Acadêmico: Número de matrícula, Curso, Série/Ano, Turno, Status (Ativo/Inativo), Observações

▶️ Como rodar o projeto
1️⃣ Clonar o repositório
git clone https://github.com/seu-usuario/matricula.git
cd matricula

2️⃣ Criar e ativar ambiente virtual
# Windows
python -m venv venv
venv\Scripts\activate

# Linux/Mac
python -m venv venv
source venv/bin/activate

3️⃣ Instalar dependências
pip install -r requirements.txt

4️⃣ Migrar o banco de dados
python manage.py migrate

5️⃣ Rodar o servidor
python manage.py runserver


👉 O sistema estará disponível em: http://127.0.0.1:8000

📂 Estrutura do Projeto
matricula/
│
├── alunos/              # App principal (CRUD de alunos)
│   ├── migrations/      
│   ├── templates/       
│   │   └── alunos/      # Templates HTML
│   ├── models.py        # Modelo Aluno
│   ├── views.py         # Lógica das views
│   ├── forms.py         # Formulário Django
│
├── matricula/           # Configurações do projeto
│   ├── settings.py      
│   ├── urls.py          
│
├── manage.py
├── requirements.txt
└── README.md
