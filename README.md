[README.md](https://github.com/user-attachments/files/26288676/README.md)
# 🌍 Consulta del Viajero

Aplicación web para la gestión clínica de la **consulta del viajero internacional**. Desarrollada como herramienta de apoyo a la práctica clínica en medicina del viajero.

## ¿Qué hace?

Permite registrar de forma estructurada los datos de cada paciente que acude a consulta previo a un viaje internacional, y genera automáticamente los documentos y recomendaciones necesarios.

### Funcionalidades principales

- **Formulario multipaso** con los datos clínicos y del viaje relevantes para la consulta
- **Identificación anonimizada** del paciente (iniciales + fecha de nacimiento + sexo) para seguimiento de visitas repetidas
- **Guía de malaria SEMTSI 2025** integrada: consulta rápida por país con niveles de riesgo, especies de Plasmodium, temporada de lluvia y recomendaciones de quimioprofilaxis
- **Alertas automáticas** al introducir destinos: nivel de riesgo de malaria por zonas geográficas
- **Warnings clínicos** de vacunas vivas atenuadas (fiebre amarilla, tifoidea oral) en situaciones de riesgo: embarazo, posible embarazo, lactancia, inmunosupresión, antecedentes de inmunocompromiso y edad ≥65 años
- **Vacunas a administrar**: pestaña con las vacunas, quimioprofilaxis y tratamiento de reserva de las hojas del CVI de Gijón (hoja pediátrica si el paciente tiene menos de 16 años), para marcar lo que se pauta o recomienda; checklists de contraindicaciones de **fiebre amarilla** y **dengue** que se rellenan solas con lo ya contestado en el cuestionario, y solicitud de **serología** (IgG anti-VHA, anti-HBs, IgG sarampión) al centro de salud
- **Texto para la historia clínica**: al guardar se genera un resumen en texto plano y se copia al portapapeles, listo para pegar en el campo de texto libre
- **Autoguardado**: una vez guardado un caso, cualquier cambio posterior se guarda solo en la base de datos
- **Informe Word** descargable con todos los datos de la consulta
- **Prompt para Claude** generado automáticamente con todos los datos del caso, incluyendo la información de malaria de la guía SEMTSI, listo para obtener recomendaciones de vacunación y quimioprofilaxis
- **Base de datos local** acumulativa en un archivo .json del ordenador (Chrome/Edge), no en el almacenamiento del navegador
- **Exportación CSV** de todos los casos guardados para explotación posterior
- **Aviso de paciente ya registrado** al teclear el ID: muestra sus viajes previos y permite abrir uno o empezar un **viaje nuevo** que conserva antecedentes y vacunas previas (incluidas las pautadas en el último viaje)
- **Lista de hoy** en la barra lateral: los pacientes creados o abiertos hoy, en el orden en que entraron, sin reordenarse al editar; búsqueda por ID, iniciales, fecha de nacimiento, destino o fecha
- **Selección de dosis** (1ª, 2ª, 3ª, recuerdo) en las vacunas de varias dosis, que pasa a la historia y al resumen
- **Abrir, editar y actualizar** casos guardados, y crear una **nueva visita** a partir de un caso previo
- **Consultas de grupo**: pestañas por viajero, datos del viaje compartidos, tablas viajero × vacuna en vacunas previas y en vacunas a administrar, cambio de viajero desde la barra fija superior, guardado del grupo completo y **prompt de grupo** para Claude
- **Recuperación automática** de la consulta en curso si se recarga o cierra la página sin guardar

## Cómo usar

Accede directamente desde el navegador:

👉 **https://evafbreton.github.io/consulta-viajero/**

No requiere instalación ni registro. Los datos se guardan en un archivo .json de tu ordenador (en navegadores sin esa opción, en el propio navegador).

## Fuentes

- Guía de recomendaciones para la prevención de malaria en viajeros internacionales — **SEMTSI 2025**
- CDC Yellow Book
- WHO International Travel and Health

## Aviso

Esta herramienta es un apoyo a la práctica clínica y **no sustituye el juicio clínico del profesional**. Las recomendaciones deben individualizarse siempre según el perfil de cada paciente.

---

*Desarrollado para uso clínico interno en medicina del viajero.*
