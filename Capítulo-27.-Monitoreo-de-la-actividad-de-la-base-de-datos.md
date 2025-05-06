[27.1. Herramientas estándar de Unix](https://www.postgresql.org/docs/17/monitoring-ps.html)

[27.2. El sistema de estadísticas acumulativas](https://www.postgresql.org/docs/17/monitoring-stats.html)

[27.2.1. Configuración de la recopilación de estadísticas](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-STATS-SETUP)

[27.2.2. Visualización de estadísticas](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-STATS-VIEWS)

[27.2.3.pg_stat_activity](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW)

[27.2.4.pg_stat_replication](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-REPLICATION-VIEW)

[27.2.5.pg_stat_replication_slots](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-REPLICATION-SLOTS-VIEW)

[27.2.6.pg_stat_wal_receiver](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-WAL-RECEIVER-VIEW)

[27.2.7.pg_stat_recovery_prefetch](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-RECOVERY-PREFETCH)

[27.2.8.pg_stat_subscription](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-SUBSCRIPTION)

[27.2.9.pg_stat_subscription_stats](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-SUBSCRIPTION-STATS)

[27.2.10.pg_stat_ssl](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-SSL-VIEW)

[27.2.11.pg_stat_gssapi](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-GSSAPI-VIEW)

[27.2.12.pg_stat_archiver](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-ARCHIVER-VIEW)

[27.2.13.pg_stat_io](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-IO-VIEW)

[27.2.14.pg_stat_bgwriter](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-BGWRITER-VIEW)

[27.2.15.pg_stat_checkpointer](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-CHECKPOINTER-VIEW)

[27.2.16.pg_stat_wal](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-WAL-VIEW)

[27.2.17.pg_stat_database](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-DATABASE-VIEW)

[27.2.18.pg_stat_database_conflicts](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-DATABASE-CONFLICTS-VIEW)

[27.2.19.pg_stat_all_tables](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-ALL-TABLES-VIEW)

[27.2.20.pg_stat_all_indexes](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-ALL-INDEXES-VIEW)

[27.2.21.pg_statio_all_tables](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STATIO-ALL-TABLES-VIEW)

[27.2.22.pg_statio_all_indexes](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STATIO-ALL-INDEXES-VIEW)

[27.2.23.pg_statio_all_sequences](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STATIO-ALL-SEQUENCES-VIEW)

[27.2.24.pg_stat_user_functions](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-USER-FUNCTIONS-VIEW)

[27.2.25.pg_stat_slru](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-PG-STAT-SLRU-VIEW)

[27.2.26. Funciones estadísticas](https://www.postgresql.org/docs/17/monitoring-stats.html#MONITORING-STATS-FUNCTIONS)

[27.3. Visualización de bloqueos](https://www.postgresql.org/docs/17/monitoring-locks.html)

[27.4. Informes de progreso](https://www.postgresql.org/docs/17/progress-reporting.html)

[27.4.1. ANALIZAR Informes de progreso](https://www.postgresql.org/docs/17/progress-reporting.html#ANALYZE-PROGRESS-REPORTING)

[27.4.2. Informes de progreso del CLÚSTER](https://www.postgresql.org/docs/17/progress-reporting.html#CLUSTER-PROGRESS-REPORTING)

[27.4.3. Informe de progreso de COPIA](https://www.postgresql.org/docs/17/progress-reporting.html#COPY-PROGRESS-REPORTING)

[27.4.4. CREAR ÍNDICE Informe de progreso](https://www.postgresql.org/docs/17/progress-reporting.html#CREATE-INDEX-PROGRESS-REPORTING)

[27.4.5. Informe de progreso de VACUUM](https://www.postgresql.org/docs/17/progress-reporting.html#VACUUM-PROGRESS-REPORTING)

[27.4.6. Informes de progreso de la copia de seguridad básica](https://www.postgresql.org/docs/17/progress-reporting.html#BASEBACKUP-PROGRESS-REPORTING)

[27.5. Rastreo dinámico](https://www.postgresql.org/docs/17/dynamic-trace.html)

[27.5.1. Compilación para seguimiento dinámico](https://www.postgresql.org/docs/17/dynamic-trace.html#COMPILING-FOR-TRACE)

[27.5.2. Sondas integradas](https://www.postgresql.org/docs/17/dynamic-trace.html#TRACE-POINTS)

[27.5.3. Uso de sondas](https://www.postgresql.org/docs/17/dynamic-trace.html#USING-TRACE-POINTS)

[27.5.4. Definición de nuevas sondas](https://www.postgresql.org/docs/17/dynamic-trace.html#DEFINING-TRACE-POINTS)

[27.6. Monitoreo del uso del disco](https://www.postgresql.org/docs/17/diskusage.html)

[27.6.1. Determinación del uso del disco](https://www.postgresql.org/docs/17/diskusage.html#DISK-USAGE)
# 
[27.6.2. Fallo de disco lleno](https://www.postgresql.org/docs/17/diskusage.html#DISK-FULL)

Un administrador de base de datos con frecuencia se pregunta: "¿Qué está haciendo el sistema en este momento?" . Este capítulo explica cómo averiguarlo.

Existen diversas herramientas para monitorizar la actividad de la base de datos y analizar el rendimiento. La mayor parte de este capítulo se dedica a describir el sistema de estadísticas acumulativas de PostgreSQL, pero no se deben descuidar los programas habituales de monitorización de Unix, como ps, top, iostaty vmstat. Además, una vez identificada una consulta con bajo rendimiento, podría ser necesario realizar una investigación más exhaustiva mediante el comando de PostgreSQL[EXPLAIN](https://www.postgresql.org/docs/17/sql-explain.html) . [La Sección 14.1](https://www.postgresql.org/docs/17/using-explain.html) describe EXPLAINy otros métodos para comprender el comportamiento de una consulta individual.