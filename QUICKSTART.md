# 🎯 GUÍA RÁPIDA DE EJECUCIÓN

## Arranque del Sistema

### Opción 1: Docker Compose (RECOMENDADO)
```bash
# Clonar y entrar al repo
git clone https://github.com/JUAN-855/proyecto-kepler.git
cd proyecto-kepler

# Iniciar todos los servicios
docker-compose up

# Esperar 2-3 minutos mientras se construyen las imágenes y se inicializa MySQL
```

### Opción 2: Localhost con puertos distintos
```bash
docker-compose -f docker-compose-local.yml up
```

---

## Verificación del Sistema

Una vez que todos los servicios están corriendo, verificar:

```bash
# 1. Voyager IX (Prolog)
curl http://localhost:5001/health
# Resultado: {"status":"ok","service":"Voyager IX"}

# 2. HERMES (Haskell)
curl http://localhost:5002/health
# Resultado: {"status":"ok","service":"HERMES Relay Satellite",...}

# 3. ATLAS (Java)
curl http://localhost:5003/health
# Resultado: {"status":"ok","service":"ATLAS Mission Coordinator",...}

# 4. GROUND (MySQL + Java)
curl http://localhost:5004/health
# Resultado: {"status":"ok","service":"GROUND Data Persistence",...}
```

---

## Flujo de Transmisión Completo

### Paso 1: Generar Alerta en Voyager IX
```bash
curl -X POST http://localhost:5001/generate-alert \
  -H "Content-Type: application/json" \
  -d '{
    "mission_id": "mission-kepler-ix-001",
    "ra": 123.456789,
    "dec": -45.789123,
    "spectral_data": [0.5, 0.6, 0.7],
    "thermal_reading": 280,
    "sensor_status": {
      "optical": true,
      "spectral": true,
      "thermal": true
    }
  }'
```

**Resultado esperado**: 
- Status: 201 Created
- Contiene: `alert_id`, `anomaly_detected: true`, `confidence_level: 0.92`

### Paso 2: Ver Datos Persistidos en GROUND
```bash
# Ver resumen de misión
curl http://localhost:5004/mission-summary/mission-kepler-ix-001

# Ver estado de base de datos
curl http://localhost:5004/debug/database
```

### Paso 3: Verificar en MySQL (opcional)
```bash
docker exec -it kepler-ground-mysql mysql -u kepler_user -pkepler_pass_secure kepler_ground

mysql> SELECT COUNT(*) as total_alerts FROM alerts;
mysql> SELECT * FROM transmission_trace;
mysql> SELECT GROUP_CONCAT(node_name ORDER BY node_order SEPARATOR ' -> ') 
       FROM transmission_trace 
       GROUP BY alert_id;
```

---

## Cliente Julia - Análisis

El cliente Julia se ejecuta automáticamente después de que GROUND esté disponible.

Para ver los logs:
```bash
docker logs kepler-cliente-local
```

Para ejecutar manualmente:
```bash
docker exec -it kepler-cliente julia --project=/app /app/client.jl
```

---

## Estructura de Ramas

```
main                          ← Documentación y composición
├── voyager-ix-prolog         ← Sistema experto (Integrante 1)
├── hermes-haskell            ← Verificación SHA-256 (Integrante 2)
├── atlas-java                ← Coordinación (Integrante 2)
├── ground-mysql              ← Persistencia (Integrante 3)
├── cliente-julia             ← Análisis (Integrante 3)
└── docs-informe              ← Documentación y decisiones técnicas
```

Cada rama contiene su componente independiente y puede ser revisada/probada separadamente.

---

## Checklist de Demo

- [ ] Todos los contenedores están corriendo (`docker ps`)
- [ ] Health checks pasan en los 4 servicios principales
- [ ] Generar alerta en Voyager IX
- [ ] Verificar en MySQL que la alerta fue persistida
- [ ] Ejecutar análisis Julia
- [ ] Mostrar cadena de trazabilidad (`transmission_trace`)
- [ ] Demostrar pureza de HERMES (mismo input = mismo SHA-256)
- [ ] Consultahistorial desde Julia

---

## Troubleshooting

### "Connection refused" en GROUND
```bash
# Esperar más tiempo a que MySQL esté listo
docker logs kepler-ground-mysql | grep "ready for connections"

# O reiniciar GROUND después de MySQL
docker restart kepler-ground-local
```

### "Port already in use"
```bash
# Si puerto 5001-5005 están ocupados
lsof -i :5001
kill -9 <PID>

# O usar docker-compose-local.yml con puertos diferentes
```

### Julia no se conecta a GROUND
```bash
# Verificar que GROUND está respondiendo
curl http://localhost:5004/health

# Ver logs del cliente
docker logs -f kepler-cliente-local
```

---

## Archivos Clave

| Archivo | Propósito |
|---------|-----------|
| `docker-compose.yml` | Orquestación principal |
| `shared/messages.json` | Esquema de interfaz entre componentes |
| `shared/database-schema.sql` | Estructura completa de MySQL |
| `docs/INFORME.md` | Justificación técnica de paradigmas |
| `docs/DIAGRAMA_SECUENCIA.md` | Flujos de datos visualizados |

---

## URLs Útiles

| Servicio | URL | Propósito |
|----------|-----|----------|
| Voyager IX | http://localhost:5001 | Sistema experto |
| HERMES | http://localhost:5002 | Verificación |
| ATLAS | http://localhost:5003 | Coordinación |
| GROUND | http://localhost:5004 | Persistencia |
| Análisis | Automático | Cliente Julia |

---

## Contacto y Preguntas

**Profesor**: John Harold Morales Vélez  
**Proyecto**: Paradigmas del Lenguaje 2026-01  
**Equipo**: 3 integrantes
