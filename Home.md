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

<h3>🔐 Inicio de sesión</h3> <p>Accede con tu usuario y contraseña.</p> 
   <p><em><img src="https://raw.githubusercontent.com/far0010/TFGUBU-Fran_Arroyo/main/project-docs/memoria/img/ima1_Log.png"     alt="Pantalla de inicio de sesión" width="300"/></em></p>

<h3>🏠 Menú de Inicio</h3> <p>Al iniciar sesión, accederás al menú principal de la aplicación. </p> 
<p><em><img src="https://raw.githubusercontent.com/far0010/TFGUBU-Fran_Arroyo/main/project-docs/memoria/img/pantalla de inicio.png" alt="Menú principal" width="300"/></em></p>

<h3>⚙️ Administración</h3> <p>Desde este módulo se gestionan elementos clave como responsables y proyectos. A continuación se describe cada submenú:</p>

<h4>📌 Responsables</h4> <p><em>Desde este menú podremos gestionar los responsables de los proyectos, modificarlos, crearlos y suprimirlos</em></p> <p><em><img src="https://github.com/far0010/TFGUBU-Fran_Arroyo/blob/main/project-docs/memoria/img/ima2_Resp.png" alt="Responsables" width="300"/>
<img src="https://github.com/far0010/TFGUBU-Fran_Arroyo/blob/main/project-docs/memoria/img/ima2_Resp2.png" alt="Responsables" width="300"/>
</em></p>

<h4>📌 Proyectos</h4> <p><em>Al igual que en el caso anterior desde esta opción podremos gestionar los proyecto que están asignados a un responsable</em></p> <p><em><img src="https://github.com/far0010/TFGUBU-Fran_Arroyo/blob/main/project-docs/memoria/img/ima3_Proy.png" alt="Proyectos" width="300"/></em></p>

<h3>📅 Convocatorias</h3> <p>Este módulo permite gestionar convocatorias activas. Cada sección incluye descripción e imagen correspondiente:</p>

<h4>Mantenimiento</h4> <p><em>En este menú podremos gestionar las convocatorias, abrir las y modificarlas asociándolas a un proyecto, indicando error si excede de la duración del mismo y en todo caso avisando del tiempo restante</em></p> 
<p><em><img src="https://github.com/far0010/TFGUBU-Fran_Arroyo/blob/main/project-docs/memoria/img/ima3_Conv1.png" alt="Convocatorias" width="300"/>
<img src="https://github.com/far0010/TFGUBU-Fran_Arroyo/blob/main/project-docs/memoria/img/ima3_Conv2.png" alt="Convocatorias" width="300"/>
</em></p>

<h4>Solicitante</h4> <p><em>Aquí podremos ir incluyendo los solicitantes de las convocatorias, verificando el sistema si tienen la titulación suficiente al seleccionar la convocatoria, o si esta, está cerrada</em></p> 
<p><em><img src="https://github.com/far0010/TFGUBU-Fran_Arroyo/blob/main/project-docs/memoria/img/ima4_Sol.png" alt="Solicitante" width="300"/>
<img src="https://github.com/far0010/TFGUBU-Fran_Arroyo/blob/main/project-docs/memoria/img/ima4_Sol1.png" alt="Solicitante" width="300"/>
</em></p>

<h3>📄 Contrato</h3> <p>Desde esta sección se pueden gestionar contratos mediante las siguientes acciones:</p>

<h4>Crear</h4> <p><em>[Descripción]</em></p> <p><em>[imagen]</em></p>

<h4>Renovación</h4> <p><em>[Descripción]</em></p> <p><em>[imagen]</em></p>

<h4>Renuncia</h4> <p><em>[Descripción]</em></p> <p><em>[imagen]</em></p>

<h3>📊 Informes</h3> <p>El módulo de informes permite obtener información clave del sistema:</p>

<h4>Nómina-mes</h4> <p><em>[Descripción]</em></p> <p><em>[imagen]</em></p>

<h4>Vencimientos</h4> <p><em>[Descripción]</em></p> <p><em>[imagen]</em></p>

</details>


![Under Construction](https://raw.githubusercontent.com/far0010/TFGUBU-Fran_Arroyo/38169a42b561843195affc2220f2e8f14fee9f74/project-docs/memoria/img/underconst.jpg)