# GA-EXP-02 — FORM: Informe de Coevaluación de Exposiciones

**Universidad Técnica Estatal de Quevedo (UTEQ)**  
Facultad de Ciencias de la Computación · Carrera de Ingeniería en Software  
**Asignatura:** Aplicaciones Distribuidas (`ISR-701`) — Séptimo nivel, Paralelo "A"  
**Docente:** Gleiston Cicerón Guerrero Ulloa, PhD  
**Evaluador:** Luis Jeremy Jaramillo Acosta (`@JeremyJaramillo72`) — Equipo **EJPZ**  
**Sesiones evaluadas:** 26/11/2026 y 03/12/2026  
**Período académico:** SPA 2026–2027  

---

## 1. Equipos evaluados y calificaciones sugeridas

| Equipo | Tema | Sesión y horario | D1 | D2 | D3 | D4 | D5 | D6 | Nota sugerida |
| :--- | :--- | :---: | :-: | :-: | :-: | :-: | :-: | :-: | :---: |
| **CGHL** | Computación paralela (síncrona, asunción, - hilos) | 26/11/2026 · 08:30–09:00 (30 min) | 4 | 4 | 3 | 3 | 4 | 4 | **9.1 / 10** (`9.125`) |
| **MPSZ** | Mensajería Publish/Subscribe (MQTT, JMS y AMQP) | 03/12/2026 · 09:00–09:30 (30 min) | 4 | 4 | 3 | 4 | 4 | 4 | **9.6 / 10** (`9.625`) |
| **CCEG** | Servicios web SOAP y REST | 03/12/2026 · 09:35–10:05 (30 min) | 4 | 4 | 3 | 4 | 4 | 3 | **9.4 / 10** (`9.375`) |
| **LMRT** | RPC, gRPC y RMI | 26/11/2026 y 03/12/2026 (30 min) | 4 | 4 | 4 | 3 | 4 | 4 | **9.5 / 10** (`9.5`) |

---

## 2. Estructura del repositorio

```text
GA-EXP-02--FORM---Coevaluaci-n-de-la-exposici-n./
├── main.tex                                     # Informe de coevaluación en LaTeX (plantilla GA-EXP-02)
├── hojas_campo/
│   ├── equipo_CGHL.jpg                          # Fotografía manuscrita de hoja de campo (Equipo CGHL)
│   ├── equipo_MPSZ.jpg                          # Captura de apuntes en Bloc de notas (Equipo MPSZ)
│   ├── equipo_CCEG.png                          # Captura de apuntes en Bloc de notas (Equipo CCEG)
│   ├── equipo_LMRT.jpg                          # Captura de apuntes en Bloc de notas (Equipo LMRT)
│   ├── apuntes_equipo_MPSZ_PubSub.txt           # Apuntes de exposición (Equipo MPSZ)
│   ├── apuntes_equipo_CCEG_SOAP_REST.txt        # Apuntes de exposición (Equipo CCEG)
│   └── apuntes_equipo_LMRT_RPC_gRPC_RMI.txt     # Apuntes de exposición (Equipo LMRT)
├── .gitignore                                   # Exclusión de archivos auxiliares de compilación LaTeX
└── README.md                                    # Resumen de evaluaciones e instrucciones de compilación
```

---

## 3. Instrucciones de compilación en LaTeX

Compilar desde la raíz del repositorio con `pdflatex` (TeX Live, MiKTeX u Overleaf):

```bash
pdflatex main.tex
pdflatex main.tex
```
