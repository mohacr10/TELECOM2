# TELECOM2

Este proyecto consiste en un pipeline de datos desarrollado en Python para la integración y análisis de información de ventas proveniente de múltiples sucursales (loja_1 a loja_4). El flujo de trabajo se realizó en Google Colab integrando datos almacenados en Google Drive.
🎯 Objetivos del Proyecto
• Conectar un entorno de desarrollo en la nube con almacenamiento persistente (Google Drive).
• Automatizar la lectura de múltiples fuentes de datos en formato CSV.
• Consolidar la información para realizar un análisis descriptivo inicial de productos, categorías, precios y costos de envío (frete).
🛠️ Tecnologías y Librerías
• Python 3.x
• Pandas: Para la manipulación, limpieza y exploración de los DataFrames.
• Google Colab: Como entorno de ejecución.
• Git/GitHub: Para el control de versiones y documentación del proceso.
🗂️ Estructura de los Datos
El notebook procesa archivos CSV con la siguiente estructura base:
• Producto / Produto: Identificación del artículo.
• Categoría del Producto: Clasificación (Muebles, Electrodomésticos, Instrumentos Musicales, etc.).
• Precio / Preço: Valor unitario del producto.
• Envío / Frete: Costo logístico asociado a la entrega.
🚀 Cómo utilizar este repositorio
