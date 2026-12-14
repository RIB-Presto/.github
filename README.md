# RIB Presto · Ejemplos y herramientas

Repositorios públicos con **ejemplos, plantillas y utilidades** para automatizar y ampliar **Presto**, el software de presupuestos, mediciones y control de costes de obra de RIB.

Todo el contenido se publica bajo **The Unlicense** (dominio público): puedes copiarlo, adaptarlo y reutilizarlo libremente.

---

## 🧭 ¿Por dónde empiezo?

| Quiero… | Repositorio | Tecnología |
| ------- | ----------- | ---------- |
| Automatizar tareas dentro de Presto de escritorio | [Ejemplo-de-complemento-para-adaptar-a-otros-usos](https://github.com/RIB-Presto/Ejemplo-de-complemento-para-adaptar-a-otros-usos) → ejemplo sencillo y comentado para empezar | VBScript |
| | [Ejemplos-Vbs](https://github.com/RIB-Presto/Ejemplos-Vbs) → 12 complementos listos para usar | VBScript |
| Probar el Web API de Presto sin programar | [Coleccion-Postman-Uso-de-Presto-Web-API](https://github.com/RIB-Presto/Coleccion-Postman-Uso-de-Presto-Web-API) | Postman |
| Crear mi propia aplicación conectada a Presto Cloud | [PrestoCloud-client-base](https://github.com/RIB-Presto/PrestoCloud-client-base) → esqueleto de proyecto | C# / .NET 8 |
| | [PrestoCloud-massive-insertion](https://github.com/RIB-Presto/PrestoCloud-massive-insertion) → ejemplo de inserción masiva | C# / .NET 8 |
| | [PrestoCloud-massive-getting](https://github.com/RIB-Presto/PrestoCloud-massive-getting) → ejemplo de extracción masiva | C# / .NET 8 |

---

## 🖥️ Complementos VBScript (Presto de escritorio)

Scripts que se ejecutan desde los complementos de Presto y trabajan sobre la obra abierta: corregir datos, recodificar, exportar a Excel o PDF, generar informes, etc.

Requieren Presto en Windows con VBScript habilitado.

## ☁️ Web API de Presto (Presto Cloud)

El Web API permite trabajar con Presto Cloud desde otras aplicaciones: iniciar sesión, navegar por carpetas y archivos, abrir obras y leer o escribir datos.

Recomendación de recorrido:

1. Importar la **colección de Postman** y comprobar el acceso con el flujo *Comunicación básica*.
2. Clonar **PrestoCloud-client-base** y añadir la lógica propia.
3. Consultar los ejemplos de **inserción** y **extracción masiva** como referencia.

Requieren acceso a un servidor con el Web API de Presto y credenciales válidas.

---

## 📄 Licencia

[The Unlicense](https://unlicense.org/): software libre de dominio público.
