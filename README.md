Los archivos EPUB y PDF se compilan con el software [Pandoc](https://pandoc.org/)

Para generar el PDF, se debe instalar la herramienta wkhtmltopdf.

Y la fuente utilizasa es [Montserrat](https://fonts.google.com/?query=montserrat)

Para generar el archivo EPUB, ejecute en un terminal que se encuentre en parado en la carpeta del manual
```bash
pandoc manual_termosmart.md -o manual_termosmart.epub --css estilo.css
```

Para generar el archivo PDF, ejecute en un terminal que se encuentre en parado en la carpeta del manual
```bash
pandoc manual_termosmart.md -o manual_termosmart.pdf --pdf-engine="C:\Program Files\wkhtmltopdf\bin\wkhtmltopdf.exe" --css estilo.css --pdf-engine-opt="--footer-html" --pdf-engine-opt="C:\Users\Matias\Desktop\Enertik\Proyectos\Manuales\Termosmart\footer.html" --pdf-engine-opt="--margin-top" --pdf-engine-opt="11" --pdf-engine-opt="--margin-right" --pdf-engine-opt="10" --pdf-engine-opt="--margin-bottom" --pdf-engine-opt="15" --pdf-engine-opt="--margin-left" --pdf-engine-opt="10"
