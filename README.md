# TAPRC-2026

Repositorio focado em aulas de Topicos avancados em programacao sobre Azure Functions.

## Timer Trigger

Esta aplicacao usa Python com o modelo v2 do Azure Functions. A funcao `timer_trigger` e executada a cada 5 minutos por padrao.

### Executar localmente

1. Crie e ative um ambiente virtual:

	```powershell
	py -m venv .venv
	.\.venv\Scripts\Activate.ps1
	```

2. Instale as dependencias:

	```powershell
	python -m pip install -r requirements.txt
	```

3. Inicie o host local:

	```powershell
	func start
	```

O intervalo pode ser alterado pela configuracao `TIMER_SCHEDULE` em `local.settings.json`, usando o formato CRON de seis campos do Azure Functions.

### Desenho do projeto
<img width="1887" height="1043" alt="image" src="https://github.com/user-attachments/assets/919c9715-1bac-4a07-915b-f92cff9c315c" />

### Dashboard
<img width="1202" height="682" alt="image" src="https://github.com/user-attachments/assets/ae679689-c045-42a4-89e4-114e562244aa" />
