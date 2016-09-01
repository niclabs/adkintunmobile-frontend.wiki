Scheduler
-----------------------
El Scheduler se encuentra en **app/automatization/scheduler_manager.py**, se puede ver que en este ejemplo se escribe 2 veces una misma fecha:
```
def start_scheduler():
    scheduler = BackgroundScheduler()
    start_date = get_first_day()
    scheduler.add_job(monthly_import, "cron", id="monthly import", replace_existing=True,
                      day="2", hour="0", minute="0", start_date=start_date)
    scheduler.start()


def get_first_day():
    return datetime.now().replace(day=2, hour=0, minute=0, second=0, microsecond=0)
```

El _start_date_ marca el inicio de un intervalo de funcionamiento, mientras que la repetición de **day="2", hour="0", minute="0"** marca una restricción estricta. Si no se desea ser tan exacto, se puede utilizar el parámetro _end_date_ para completar un intervalo válido en el cual puede ser ejecutado. Más documentación de como funciona un scheduler cron [aquí](https://apscheduler.readthedocs.io/en/latest/modules/triggers/cron.html?highlight=cron#module-apscheduler.triggers.cron)

Importación
-----------------------
Las funciones de importaciones existentes se encuentran en **app/importation/general_importation.py** y la función que incluye todas las importaciones mensuales en **app/importation/monthly_importation.py**, no se realiza importación mensual directa de las antenas, pero las encargadas de importar conteo de eventos gsm y medición de señales importan la antenna si ven que no existe ese **ID** en el sistema.
