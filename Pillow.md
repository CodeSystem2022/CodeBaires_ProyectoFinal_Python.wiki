PIL es una librería gratuita que permite la edición de imágenes directamente desde Python. Soporta una variedad de formatos, incluídos los más utilizados como GIF, JPEG y PNG. Una gran parte del código está escrito en C, por cuestiones de rendimiento.

Debido a que la librería soporta únicamente hasta la versión 2.7 de Python y, al parecer, no pretende avanzar con el desarrollo, Alex Clark y en colaboración con otros programadores ha desarrollado Pillow, una bifuración más «amigable», según el autor, de PIL que pretende mantener una librería estable y que se adapte a las nuevas teconologías (Python 3.x). Por esta razón, nosotros utilizamos Pillow.

### ImageTk
Se utiliza para convertir las imágenes en un formato compatible con la biblioteca Tkinter

### Image
Se utiliza para abrir y manipular imágenes

Documentación disponible:
https://pypi.org/project/Pillow/