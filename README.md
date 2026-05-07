app/
├── core/                     # 🧠 DOMINIO (NO depende de nada)
│   ├── entities/            # Modelos puros (Job, Profile)
│   ├── value_objects/       # Salary, JobType, etc
│   ├── interfaces/          # Contratos (repos, scrapers, llm)
│   └── services/            # Lógica de negocio pura
│
├── application/             # ⚙️ CASOS DE USO
│   ├── use_cases/
│   │   ├── search_jobs.py
│   │   ├── get_recommendations.py
│   │   └── create_profile.py
│   └── dto/                 # Request/response internos
│
├── infrastructure/          # 🔌 IMPLEMENTACIONES externas
│   ├── db/
│   │   ├── models/          # SQLAlchemy
│   │   ├── repositories/    # Implementan interfaces del core
│   │   └── session.py
│   │
│   ├── scrapers/
│   │   ├── adapters/        # LinkedIn, Indeed
│   │   └── utils/
│   │
│   ├── llm/
│   │   ├── chains/
│   │   └── llm_factory.py
│   │
│   └── cache/
│       └── redis.py
│
├── interfaces/              # 🌐 Entrada/salida (frameworks)
│   ├── api/
│   │   ├── v1/
│   │   │   ├── routes/
│   │   │   └── schemas/
│   │   └── dependencies.py
│   │
│   └── workers/             # Celery
│       ├── tasks/
│       └── celery_app.py
│
├── main.py                  # FastAPI app
└── config.py

uv run uvicorn app.main:app --reload



sqlalchemy.exc.ProgrammingError: (psycopg2.errors.UndefinedObject) type "vector" does not exist