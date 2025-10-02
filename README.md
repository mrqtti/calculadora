import http.server
import socketserver
from urllib.parse import parse_qs

PORT = 8080

# Operaciones matemáticas
def realizar_operacion(operacion):
    try:
        # Se evalúa la operación que el usuario pide
        resultado = eval(operacion)
        return str(resultado)
    except Exception as e:
        return f"Error: {str(e)}"

class MiManejador(http.server.SimpleHTTPRequestHandler):
    def do_GET(self):
        # Verificamos si la URL contiene parámetros
        if self.path.startswith('/calcular'):
            # Extraer parámetros de la URL
            parametros = parse_qs(self.path[9:])
            operacion = parametros.get('operacion', [None])[0]
            if operacion:
                resultado = realizar_operacion(operacion)
                # Devolver el resultado como HTML
                self.enviar_respuesta(f'<h1>Resultado: {resultado}</h1>')
            else:
                self.enviar_respuesta('<h1>Error: No se proporcionó una operación</h1>')
        else:
            # Si no es una solicitud para calcular, devolver la calculadora
            self.enviar_respuesta(self.html_calculadora())

    def enviar_respuesta(self, contenido):
        self.send_response(200)
        self.send_header('Content-type', 'text/html')
        self.end_headers()
        self.wfile.write(contenido.encode('utf-8'))

    def html_calculadora(self):
        # HTML con CSS mejorado para la calculadora
        return """
        <html>
        <head>
            <title>Calculadora Web en Python</title>
            <style>
                body {
                    font-family: Arial, sans-serif;
                    background-color: #f4f4f4;
                    display: flex;
                    justify-content: center;
                    align-items: center;
                    height: 100vh;
                    margin: 0;
                }
                .calculadora {
                    background-color: #ffffff;
                    padding: 30px;
                    border-radius: 8px;
                    box-shadow: 0px 4px 8px rgba(0, 0, 0, 0.1);
                    text-align: center;
                }
                h1 {
                    color: #333;
                }
                input[type="text"] {
                    width: 200px;
                    padding: 10px;
                    font-size: 16px;
                    margin-bottom: 20px;
                    border: 1px solid #ddd;
                    border-radius: 4px;
                    text-align: center;
                }
                input[type="submit"] {
                    background-color: #4CAF50;
                    color: white;
                    padding: 12px 20px;
                    font-size: 16px;
                    border: none;
                    border-radius: 4px;
                    cursor: pointer;
                    transition: background-color 0.3s;
                }
                input[type="submit"]:hover {
                    background-color: #45a049;
                }
                .resultado {
                    margin-top: 20px;
                    font-size: 18px;
                    color: #333;
                }
                .error {
                    color: red;
                    font-size: 18px;
                }
            </style>
        </head>
        <body>
            <div class="calculadora">
                <h1>Calculadora Web en Python</h1>
                <form action="/calcular" method="get">
                    <label for="operacion">Ingresa una operación:</label><br><br>
                    <input type="text" id="operacion" name="operacion" required><br><br>
                    <input type="submit" value="Calcular">
                </form>
                <div class="resultado">
                    <!-- Aquí se mostrará el resultado o el error -->
                </div>
            </div>
        </body>
        </html>
        """

# Iniciar el servidor
def iniciar_servidor():
    handler = MiManejador
    httpd = socketserver.TCPServer(("", PORT), handler)
    print(f"Servidor corriendo en el puerto {PORT}...")
    httpd.serve_forever()

if __name__ == "__main__":
    iniciar_servidor()
    
