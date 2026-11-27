# Dashboard de Clima em Tempo Real

> Consulta de condições meteorológicas atuais com histórico de buscas salvo localmente. Primeiro projeto da jornada Full Stack Python do autor.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-API-000000?logo=flask&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-DB-003B57?logo=sqlite&logoColor=white) ![Open-Meteo](https://img.shields.io/badge/Open--Meteo-API-2E8B57)

## O que a aplicação faz

- Busca o clima de qualquer cidade em tempo real pela API Open-Meteo.
- Mostra temperatura, velocidade do vento e condição climática.
- Salva automaticamente o histórico das buscas em SQLite.

## Stack

- **Backend:** Python 3.12 e Flask
- **Dados:** SQLite com SQLAlchemy (ORM)
- **Frontend:** HTML5, Bootstrap 5 e Jinja2
- **API externa:** Open-Meteo (Geocoding e Weather Forecast)

## Arquitetura

O projeto segue um MVC simplificado:

1. **Model:** tabela `Historico` definida com SQLAlchemy.
2. **View:** templates HTML renderizados com Jinja2.
3. **Controller:** rotas Flask em `app.py` e regra de negócio em `previcao.py`.

## Como executar

```bash
git clone https://github.com/viituux/clima-python.git
cd clima-python
pip install -r requirements.txt
python CLIMA/app.py
```

Acesse a aplicação no endereço local indicado pelo Flask no terminal.

---

## Autor

**João Victor Marques de Lima da Luz** - Desenvolvedor de Software | Full Stack - Manaus, AM

[Portfólio](https://joao-victor-marques-full-stack-developer-prv548ur7x.openbot.site) · [LinkedIn](https://linkedin.com/in/joao-victor-marques) · [GitHub](https://github.com/viituux) · joaomarques210103@gmail.com