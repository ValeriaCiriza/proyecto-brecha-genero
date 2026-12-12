# Ellas viven más. ¿Deciden más?

### La brecha de género en 217 países · Panel de Power BI con datos del Banco Mundial

![Portada del panel](capturas/01_portada.png)

Proyecto del módulo de Power BI del Bootcamp de Data (Upgrade Hub, diciembre de 2026).
A partir de una base de datos PostgreSQL con los **Indicadores del Desarrollo Mundial** del Banco Mundial, analizo en qué se diferencian las vidas de mujeres y hombres en tres dimensiones: **la salud, el poder político y el trabajo**.

---

## Las preguntas

| # | Pregunta | Respuesta corta |
|---|---|---|
| 1 | ¿Cuántos años más viven las mujeres y dónde es mayor la diferencia? | **5,2 años** de media en 2023. Más en América Latina y el Caribe (6,0) y menos en Asia meridional (3,8). 7 de los 10 países con más brecha fueron parte de la antigua URSS. |
| 2 | ¿Esa diferencia ha cambiado desde el año 2000? | **Apenas:** entre 5,1 y 5,2 años, con un pico puntual en 2020 (5,57). Las regiones se acercan entre sí. |
| 3 | ¿Cuánto han avanzado las mujeres en los parlamentos? | **Del 10,3 % de los escaños en 1997 al 26,2 % en 2025**, lejos de la paridad. España: 44,3 %. |
| 4 | ¿En los países más ricos trabajan más mujeres? | **No** (correlación 0,15). La relación tiene forma de U y pesa más la región: del 30,6 % al 58,9 %. |
| 5 | ¿Más mujeres en el parlamento va junto a menos mortalidad materna? | **Apenas** (correlación −0,17). La mortalidad materna va con la riqueza del país: 19,3 por 100.000 nacidos vivos en los países de ingreso alto frente a 358,7 en los de ingreso bajo. |

---

## Los datos

- **Fuente:** Banco Mundial, Indicadores del Desarrollo Mundial (WDI), licencia CC BY 4.0.
- **Base de datos:** PostgreSQL 16 en la nube, solo lectura, con un **esquema en estrella**:
  - `hechos`: un valor por país, indicador y año (512.890 filas);
  - `paises`: nombre, región, grupo de ingresos y si es un agregado;
  - `indicadores`: código, nombre, unidad y si un valor más alto es mejor;
  - `anios`: año y década.
- **Cobertura usada:** 217 países (sin los 48 agregados), de 1990 a 2025.

### Indicadores utilizados

| Indicador | Código WDI | Unidad |
|---|---|---|
| Esperanza de vida (mujeres) | `SP.DYN.LE00.FE.IN` | años |
| Esperanza de vida (hombres) | `SP.DYN.LE00.MA.IN` | años |
| Esperanza de vida (total) | `SP.DYN.LE00.IN` | años |
| Mujeres en el parlamento | `SG.GEN.PARL.ZS` | % de escaños |
| Participación laboral femenina | `SL.TLF.CACT.FE.ZS` | % de mujeres de 15 años o más |
| Mortalidad materna | `SH.STA.MMRT` | por 100.000 nacidos vivos |
| Tasa de fecundidad | `SP.DYN.TFRT.IN` | hijos por mujer |
| PIB per cápita (PPA) | `NY.GDP.PCAP.PP.KD` | US$ internacionales constantes de 2021 |
| Población total | `SP.POP.TOTL` | personas |

Variable calculada: **`brecha_esperanza_vida`** = esperanza de vida de las mujeres − esperanza de vida de los hombres.

---

## Herramientas

- **PostgreSQL** como origen de datos.
- **Python** en VS Code: `pandas`, `SQLAlchemy`, `psycopg2`.
- **Power BI Desktop** para el modelo y el panel.

---

## Proceso

1. **Conexión:** desde un notebook de VS Code con SQLAlchemy, uniendo `hechos` con `paises`.
2. **Exploración y limpieza:**
   - eliminación de los 48 agregados (`es_agregado = true`), como «Mundo» o «Ingreso alto»;
   - paso de formato largo a ancho: una fila por país y año, con un indicador en cada columna;
   - creación de la columna de la brecha de esperanza de vida.
3. **Año de referencia:** una tabla de cobertura por año muestra que **2023** es el último año con datos de los cinco indicadores clave para casi todos los países (la mortalidad materna termina en 2023).
4. **Exportación:** CSV limpio desde 1990, en formato español (`;` como separador y `,` como decimal), para que Power BI lea bien los decimales.
5. **Panel en Power BI:** tema propio, 5 páginas con navegación entre ellas y filtro de año sincronizado.

### Decisiones de análisis

- **Sin agregados:** para no contar dos veces ni mezclar regiones con países en los rankings.
- **Promedio, nunca suma:** todas las columnas numéricas usan promedio, porque sumar porcentajes, tasas o años de vida no tiene sentido.
- **Medias simples de países:** cada país pesa lo mismo, sin ponderar por población.
- **Ejes honestos:** los gráficos de evolución empiezan en 0, para no exagerar cambios pequeños.

---

## El panel

| Página | Qué muestra |
|---|---|
| **Portada** | Tarjetas con el dato del año elegido y minigráficos con la evolución completa. |
| **Vivir más** | Top 10 de países con más brecha, brecha por región, evolución mundial desde 2000 y evolución por región. |
| **Mujeres y poder** | Evolución de los escaños desde 1997 con la línea de paridad, top 10 de 2025, España frente a la media mundial y mapa. |
| **Trabajo, riqueza y salud** | Dispersión de PIB per cápita frente a participación laboral femenina, participación por región y dispersión de escaños frente a mortalidad materna. |
| **Conclusiones** | Las cinco respuestas y lo que no se puede concluir. |

![Vivir más](capturas/02_vivir_mas.png)
![Mujeres y poder](capturas/03_mujeres_y_poder.png)
![Trabajo, riqueza y salud](capturas/04_trabajo_riqueza_salud.png)
![Conclusiones](capturas/05_conclusiones.png)

---

## Hallazgos que no esperaba

1. **La mayor brecha de esperanza de vida está en la antigua URSS**, no en los países más pobres. En Ucrania llega a 13,3 años (80,2 frente a 66,9).
2. **Ser un país rico no hace que trabajen más mujeres:** trabajan más en los países de ingreso bajo (58,5 %) que en los de ingreso medio (48–49 %) o alto (54,6 %).
3. **Más mujeres en el parlamento no va unido a menos mortalidad materna:** la mortalidad cambia unas 18 veces entre grupos de ingresos, mientras que el porcentaje de escaños casi no cambia (23–29 %).

---

## Limitaciones

- **Correlación no es causa:** que dos indicadores vayan juntos no demuestra que uno provoque el otro.
- **Cuánto y dónde, no por qué:** los datos no explican, por ejemplo, la brecha de Ucrania o el pico de 2020.
- **Medias simples:** Andorra pesa lo mismo que la India.
- **Huecos en los datos:** no todos los países publican todos los indicadores cada año.
- **Los escaños no miden el poder real** de cada parlamento ni la calidad democrática del país.
- **Calidad de los datos:** algunos nombres de agregados pierden caracteres por la codificación (por ejemplo, «Estados pequeos del Caribe»).

---

## Estructura del repositorio

```text
proyecto-brecha-genero/
├── README.md
├── brecha_genero.pbix                 # panel de Power BI
├── brecha_genero_exploracion.ipynb    # conexión, exploración y respuestas en Python
├── genero_paises_anio.csv             # datos limpios exportados para Power BI
├── capturas/                          # imágenes de las páginas del panel
└── docs/
    └── presentacion.pdf               # presentación del proyecto
```

---

## Cómo usarlo

1. Clona el repositorio.
2. Abre `brecha_genero_exploracion.ipynb` en VS Code. Instala las librerías con `pip install sqlalchemy psycopg2-binary` y escribe tus propias credenciales de acceso a la base de datos (no se incluyen en el repositorio).
3. Abre `brecha_genero.pbix` con **Power BI Desktop** para explorar el panel.

---

## Uso de inteligencia artificial

He utilizado inteligencia artificial como apoyo para resolver dudas técnicas de Python y Power BI, revisar el diseño del panel y preparar la presentación. Las preguntas, las decisiones de análisis y la interpretación de los resultados son mías.

---

## Autora

**Valeria Ciriza** · [GitHub](https://github.com/ValeriaCiriza)

Fuente de los datos: Banco Mundial, Indicadores del Desarrollo Mundial (WDI), licencia CC BY 4.0.
