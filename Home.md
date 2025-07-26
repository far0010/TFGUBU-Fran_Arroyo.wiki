<h1>💼 Gestión de Contratos</h1>

<p>Bienvenido al manual de usuario de la aplicación en APEX, para la Gestión de Contratos GeNomIn.</p>

<h2>🧭 Manual de Usuario</h2>

<hr/>

<details>
  <summary><h2>🔧 Instalación local en Oracle + APEX + ORDS con HTTPS</h2></summary>

  <h3>📦 Requisitos</h3>
  <ul>
    <li>Oracle Database 23c Free</li>
    <li>Oracle APEX 24.1</li>
    <li>ORDS 25 standalone (Java 21 requerido)</li>
    <li>Certificado SSL (autofirmado o válido)</li>
    <li>OpenSSL (opcional para generar certificados)</li>
  </ul>

  <h3>📁 Estructura esperada de carpetas</h3>
  <pre>
C:\ords-latest\
├── apex\
│   └── images\
│       └── i\
│           ├── css\
│           ├── apex\
│           └── ...
├── certs\
│   ├── cert.pem
│   └── key.pem
├── config\
  </pre>

  <h3>🔐 Configurar ORDS con HTTPS</h3>
  <ol>
    <li>Copia tus certificados SSL a <code>C:\ords-latest\certs\</code></li>
    <li>Ejecuta los siguientes comandos:
      <pre>
ords --config C:\ords-latest\config config set standalone.https.cert "C:/ords-latest/certs/cert.pem"
ords --config C:\ords-latest\config config set standalone.https.cert.key "C:/ords-latest/certs/key.pem"
ords --config C:\ords-latest\config config set standalone.https.port 8443
ords --config C:\ords-latest\config config set standalone.doc.root "C:/ords-latest/apex/images"
      </pre>
    </li>
  </ol>

  <h3>🧪 Verificar prefijo de imágenes en APEX</h3>
  <p>Conéctate a la base de datos (<code>FREEPDB1</code>) y ejecuta:</p>
  <pre>
BEGIN
  apex_instance_admin.set_image_prefix('/i/');
  COMMIT;
END;
  </pre>

  <h3>🚀 Lanzar ORDS</h3>
  <pre>ords --config C:\ords-latest\config serve</pre>

  <h3>🌐 Acceder a la aplicación</h3>
  <ul>
    <li>Navega a <code>https://localhost:8443/ords</code> o la IP local (p.ej. <code>https://192.168.1.x:8443/ords</code>)</li>
    <li>Acepta el certificado si es autofirmado</li>
    <li>Verifica que el estilo cargue accediendo a:
      <pre>https://localhost:8443/i/apex_ui.css</pre>
    </li>
  </ul>

  <h3>💡 Sugerencias extra</h3>
  <ul>
    <li>Edita tu archivo <code>C:\Windows\System32\drivers\etc\hosts</code> para usar un alias como <code>https://apex.local</code></li>
    <li>Recuerda abrir el puerto 8443 en el firewall local</li>
    <li>Si el estilo no carga, asegúrate que la ruta de imágenes sea accesible y correcta.</li> </ul> </details>

<hr/>

<details> <summary><h2>📝 Uso de la aplicación GeNomIn</h2></summary>
📘 **Manual de Usuario (PDF)**  
Puedes consultar el manual para la versión MPV haciendo clic en el siguiente enlace:  
[Ver guía de uso v10.pdf](https://github.com/far0010/TFGUBU-Fran_Arroyo/blob/main/project-docs/memoria/guia%20de%20uso%20v10.pdf)


