# Bibliotecas de aplicação
pip install fastapi uvicorn sqlaclhemy passlib[crypt] python-jose[cryptography] python-dotenv python-multipart

# Executar a aplicação
uvicorn main:app --reload

# Módulo para migar classes para a base de dados
pip install alembic
alembic init alembic

# Configurações alembic

No ficheiro almbic.ini, alterar o caminho da base de dados (sqlalchemy.url)
No ficheiro env.py, importat a variável Base
import sys
import os
sys.path.append(os.path.abspath(os.path.join(os.path.dirname(__file__),"..")))

Ainda no ficheiro env.py, antes da linha target_metadata:
from models imports Base
target_metadata = Base.metadata

# Criar o ficheiro de migração
alembic revision --autogenerate -m "nome_migracao"
# Executar a migração
alembic upgrade head

# Dependências 
# é uma função que retorna um valor que vai ser passado como um parâmetro para outra função

# Se der erro ao testar a passord emcriptada. Executar no terminal
py -m pip uninstall passlib bcrypt
py -m pip install passlib==1.7.4 bcrypt==4.0.1