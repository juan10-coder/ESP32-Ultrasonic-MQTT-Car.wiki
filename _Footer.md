<html>
<body>
<!--StartFragment--><h1 data-start="523" data-end="629">🚗 Proyecto IoT: Carro 2WD con Detección de Obstáculos, Comunicación Segura MQTT y Panel Web Interactivo</h1>
<hr data-start="631" data-end="634">
<h2 data-start="636" data-end="654">🧭 Introducción</h2>
<p data-start="656" data-end="968">El presente documento describe el desarrollo, implementación y análisis técnico del <strong data-start="740" data-end="788">proyecto de vehículo IoT de dos ruedas (2WD)</strong> controlado mediante <strong data-start="809" data-end="838">un microcontrolador ESP32</strong>, que integra tecnologías de comunicación segura, visualización de datos en tiempo real y control remoto desde una interfaz web.</p>
<p data-start="970" data-end="1191">El sistema fue diseñado con el propósito de <strong data-start="1014" data-end="1100">demostrar la integración entre hardware, software y protocolos de comunicación IoT</strong>, aplicando buenas prácticas de seguridad, eficiencia energética y modularidad de código.</p>
<p data-start="1193" data-end="1572">El prototipo se apoya en el uso de <strong data-start="1228" data-end="1271">protocolos REST y MQTT cifrados con TLS</strong>, junto con una <strong data-start="1287" data-end="1385">interfaz gráfica basada en tecnologías web modernas (HTML5, CSS3, JavaScript, p5.js y MQTT.js)</strong>.<br data-start="1386" data-end="1389">
Este documento presenta la estructura del sistema, los endpoints, los tópicos utilizados, las librerías, el análisis de memoria y los resultados de pruebas funcionales y de seguridad.</p>
<hr data-start="1574" data-end="1577">
<h2 data-start="1579" data-end="1618">🎯 Objetivos Generales y Específicos</h2>
<p data-start="1620" data-end="1849"><strong data-start="1620" data-end="1641">Objetivo general:</strong><br data-start="1641" data-end="1644">
Diseñar y construir un <strong data-start="1667" data-end="1705">robot móvil controlado remotamente</strong> que utilice <strong data-start="1718" data-end="1747">comunicación MQTT cifrada</strong> y permita la <strong data-start="1761" data-end="1804">detección y visualización de obstáculos</strong> a través de una interfaz web en tiempo real.</p>
<p data-start="1851" data-end="1877"><strong data-start="1851" data-end="1877">Objetivos específicos:</strong></p>
<ul data-start="1878" data-end="2454">
<li data-start="1878" data-end="1977">
<p data-start="1880" data-end="1977">Implementar un sistema de detección de obstáculos utilizando un <strong data-start="1944" data-end="1974">sensor ultrasónico HC-SR04</strong>.</p>
</li>
<li data-start="1978" data-end="2100">
<p data-start="1980" data-end="2100">Desarrollar una <strong data-start="1996" data-end="2011">API RESTful</strong> en el ESP32 para permitir el control de movimiento del robot mediante peticiones HTTP.</p>
</li>
<li data-start="2101" data-end="2190">
<p data-start="2103" data-end="2190">Establecer una comunicación segura con el servidor MQTT utilizando <strong data-start="2170" data-end="2187">TLS 1.2 (WSS)</strong>.</p>
</li>
<li data-start="2191" data-end="2304">
<p data-start="2193" data-end="2304">Implementar un <strong data-start="2208" data-end="2233">panel web interactivo</strong> con radar visual y control de movimiento mediante teclado o botones.</p>
</li>
<li data-start="2305" data-end="2454">
<p data-start="2307" data-end="2454">Documentar la arquitectura del sistema, los endpoints, los tópicos MQTT, el uso de memoria, las pruebas realizadas y las oportunidades de mejora.</p>
</li>
</ul>
<hr data-start="2456" data-end="2459">
<h2 data-start="2461" data-end="2499">⚙️ Arquitectura General del Sistema</h2>
<p data-start="2501" data-end="2567">La arquitectura del proyecto se compone de tres capas principales:</p>
<ol data-start="2569" data-end="3139">
<li data-start="2569" data-end="2744">
<p data-start="2572" data-end="2744"><strong data-start="2572" data-end="2588">Capa Física:</strong><br data-start="2588" data-end="2591">
Incluye el ESP32, el puente H L298N, los motores DC, el sensor ultrasónico HC-SR04 y el servo motor encargado de rotar el sensor para formar el radar.</p>
</li>
<li data-start="2746" data-end="2947">
<p data-start="2749" data-end="2947"><strong data-start="2749" data-end="2774">Capa de Comunicación:</strong><br data-start="2774" data-end="2777">
Basada en <strong data-start="2790" data-end="2809">HTTP (API REST)</strong> para los comandos de movimiento y <strong data-start="2844" data-end="2868">MQTT con cifrado TLS</strong> para la transmisión de datos de sensores en tiempo real hacia la interfaz web.</p>
</li>
<li data-start="2949" data-end="3139">
<p data-start="2952" data-end="3139"><strong data-start="2952" data-end="2988">Capa de Visualización y Control:</strong><br data-start="2988" data-end="2991">
Desarrollada en <strong data-start="3010" data-end="3040">HTML, CSS, p5.js y MQTT.js</strong>, muestra la distancia detectada, el radar en tiempo real y permite el control remoto del vehículo.</p>
</li>
</ol>
<hr data-start="3141" data-end="3144">
<h3 data-start="3146" data-end="3189">🧩 Diagrama de Arquitectura del Sistema</h3>
<pre class="overflow-visible!" data-start="3191" data-end="3610"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-mermaid"><span>graph TD
    A[ESP32 Controlador] --&gt;|HTTP POST /move| B[Interfaz Web (p5.js + MQTT.js)]
    B --&gt;|Comandos REST| A
    A --&gt;|Sensor Ultrasónico HC-SR04| C[Detección de Obstáculos]
    A --&gt;|Publica datos cifrados MQTT TLS| D[(Broker Mosquitto TLS)]
    D --&gt;|WSS (WebSocket Secure)| B
    subgraph MQTT Topics
        T1["carro/distancia"]
        T2["carro/mapa"]
        T3["carro/movimiento"]
    end
</span></code></div></div></pre>
<hr data-start="3612" data-end="3615">
<h2 data-start="3617" data-end="3642">🧠 Descripción Técnica</h2>
<p data-start="3644" data-end="3814">El sistema está controlado por un <strong data-start="3678" data-end="3697">ESP32 DevKit v1</strong>, programado en lenguaje <strong data-start="3722" data-end="3767">C++ mediante el entorno Arduino IDE 2.3.2</strong>.<br data-start="3768" data-end="3771">
El ESP32 cumple tres funciones simultáneas:</p>
<ol data-start="3815" data-end="4026">
<li data-start="3815" data-end="3884">
<p data-start="3818" data-end="3884">Servidor web local para servir la interfaz y los endpoints REST.</p>
</li>
<li data-start="3885" data-end="3954">
<p data-start="3888" data-end="3954">Cliente MQTT seguro para enviar y recibir datos con cifrado TLS.</p>
</li>
<li data-start="3955" data-end="4026">
<p data-start="3958" data-end="4026">Controlador físico de los motores, sensor ultrasónico y servo motor.</p>
</li>
</ol>
<p data-start="4028" data-end="4427">El <strong data-start="4031" data-end="4049">sensor HC-SR04</strong> se encarga de detectar obstáculos midiendo la distancia mediante el tiempo de retorno de una onda ultrasónica.<br data-start="4160" data-end="4163">
Los datos recolectados se publican de manera continua en los tópicos MQTT <code data-start="4237" data-end="4254">carro/distancia</code> y <code data-start="4257" data-end="4269">carro/mapa</code>.<br data-start="4270" data-end="4273">
La interfaz web interpreta estas lecturas y las representa visualmente en un radar que muestra objetos cercanos en color rojo y zonas despejadas en verde.</p>
<hr data-start="4429" data-end="4432">
<h2 data-start="4434" data-end="4473">🔌 API REST: Endpoints Implementados</h2>
<p data-start="4475" data-end="4572">La API desarrollada en el ESP32 permite controlar el movimiento del robot y monitorear su estado.</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Método | Endpoint | Descripción | Ejemplo de Uso | Respuesta Esperada
-- | -- | -- | -- | --
GET | /api/v1/healthcheck | Comprueba el estado operativo del servidor. | /api/v1/healthcheck | { "status": "ok", "uptime": 42 }
POST | /api/v1/move?dir=forward&speed=200 | Envía orden de movimiento. | /api/v1/move?dir=forward | { "dir": "forward", "speed": 200 }
GET | /api/v1/move | Consulta el estado actual del movimiento. | /api/v1/move | { "dir": "stop" }

</div></div>
<p data-start="8635" data-end="8709">📸 <strong data-start="8638" data-end="8709">[Subir imagen aquí: listado de librerías instaladas en Arduino IDE]</strong></p>
<hr data-start="8711" data-end="8714">
<h2 data-start="8716" data-end="8740">🧪 Pruebas Realizadas</h2>
<h3 data-start="8742" data-end="8793">🔹 Prueba 1: Conexión WiFi y API <code data-start="8779" data-end="8793">/healthcheck</code></h3>
<p data-start="8794" data-end="9072"><strong data-start="8794" data-end="8812">Procedimiento:</strong> conectar el ESP32 a una red local e ingresar desde el navegador a la ruta <code data-start="8887" data-end="8908">/api/v1/healthcheck</code>.<br data-start="8909" data-end="8912">
<strong data-start="8912" data-end="8935">Resultado esperado:</strong> respuesta JSON con estado "ok" y tiempo de actividad.<br data-start="8989" data-end="8992">
<strong data-start="8992" data-end="9003">Estado:</strong> ✅ Éxito<br data-start="9011" data-end="9014">
<strong data-start="9014" data-end="9072">[Subir imagen aquí: respuesta del navegador o Postman]</strong></p>
<hr data-start="9074" data-end="9077">
<h3 data-start="9079" data-end="9118">🔹 Prueba 2: Envío de Comandos HTTP</h3>
<p data-start="9119" data-end="9420"><strong data-start="9119" data-end="9137">Procedimiento:</strong> enviar comandos <code data-start="9154" data-end="9163">forward</code>, <code data-start="9165" data-end="9171">left</code>, <code data-start="9173" data-end="9179">stop</code> desde la interfaz web y verificar respuesta del servidor.<br data-start="9237" data-end="9240">
<strong data-start="9240" data-end="9263">Resultado esperado:</strong> el vehículo responde con movimiento y respuesta HTTP 200 OK.<br data-start="9324" data-end="9327">
<strong data-start="9327" data-end="9338">Estado:</strong> ✅ Éxito<br data-start="9346" data-end="9349">
<strong data-start="9349" data-end="9420">[Subir imagen aquí: consola serial mostrando dirección y velocidad]</strong></p>
<hr data-start="9422" data-end="9425">
<h3 data-start="9427" data-end="9465">🔹 Prueba 3: Comunicación MQTT TLS</h3>
<p data-start="9466" data-end="9750"><strong data-start="9466" data-end="9484">Procedimiento:</strong> suscribirse a <code data-start="9499" data-end="9516">carro/distancia</code> y <code data-start="9519" data-end="9531">carro/mapa</code> desde MQTT Explorer con puerto 8883 (TLS).<br data-start="9574" data-end="9577">
<strong data-start="9577" data-end="9600">Resultado esperado:</strong> recepción periódica de datos JSON con distancia y ángulo.<br data-start="9658" data-end="9661">
<strong data-start="9661" data-end="9672">Estado:</strong> ✅ Éxito<br data-start="9680" data-end="9683">
<strong data-start="9683" data-end="9750">[Subir imagen aquí: MQTT Explorer mostrando tópicos y mensajes]</strong></p>
<hr data-start="9752" data-end="9755">
<h3 data-start="9757" data-end="9808">🔹 Prueba 4: Radar Web y Representación Gráfica</h3>
<p data-start="9809" data-end="10054"><strong data-start="9809" data-end="9827">Procedimiento:</strong> abrir la interfaz web y visualizar los objetos detectados en el radar.<br data-start="9898" data-end="9901">
<strong data-start="9901" data-end="9924">Resultado esperado:</strong> zonas verdes (libres) y rojas (obstáculos).<br data-start="9968" data-end="9971">
<strong data-start="9971" data-end="9982">Estado:</strong> ✅ Éxito<br data-start="9990" data-end="9993">
<strong data-start="9993" data-end="10054">[Subir imagen aquí: radar p5.js funcionando en navegador]</strong></p>
<hr data-start="10056" data-end="10059">
<h3 data-start="10061" data-end="10110">🔹 Prueba 5: Detección y Detención Automática</h3>
<p data-start="10111" data-end="10366"><strong data-start="10111" data-end="10129">Procedimiento:</strong> colocar un objeto a menos de 30 cm y observar el comportamiento.<br data-start="10194" data-end="10197">
<strong data-start="10197" data-end="10220">Resultado esperado:</strong> el vehículo detiene el movimiento automáticamente.<br data-start="10271" data-end="10274">
<strong data-start="10274" data-end="10285">Estado:</strong> ✅ Éxito<br data-start="10293" data-end="10296">
<strong data-start="10296" data-end="10366">[Subir imagen aquí: foto del carro deteniéndose ante un obstáculo]</strong></p>
<hr data-start="10368" data-end="10371">
<h2 data-start="10373" data-end="10402">⚙️ Limitaciones Detectadas</h2>
<ul data-start="10404" data-end="10724">
<li data-start="10404" data-end="10466">
<p data-start="10406" data-end="10466">Dependencia directa de la estabilidad de la conexión WiFi.</p>
</li>
<li data-start="10467" data-end="10533">
<p data-start="10469" data-end="10533">Incremento de consumo de RAM por la carga del certificado TLS.</p>
</li>
<li data-start="10534" data-end="10588">
<p data-start="10536" data-end="10588">Sin autenticación en la API REST (solo red local).</p>
</li>
<li data-start="10589" data-end="10657">
<p data-start="10591" data-end="10657">El radar requiere calibración manual del servo en cada reinicio.</p>
</li>
<li data-start="10658" data-end="10724">
<p data-start="10660" data-end="10724">Latencia promedio de 200–300 ms en la transmisión de datos MQTT.</p>
</li>
</ul>
<hr data-start="10726" data-end="10729">
<h2 data-start="10731" data-end="10760">🚀 Oportunidades de Mejora</h2>
<ol data-start="10762" data-end="11281">
<li data-start="10762" data-end="10841">
<p data-start="10765" data-end="10841"><strong data-start="10765" data-end="10803">Autenticación bidireccional (mTLS)</strong> para reforzar la seguridad en MQTT.</p>
</li>
<li data-start="10842" data-end="10926">
<p data-start="10845" data-end="10926">Implementar <strong data-start="10857" data-end="10894">control de velocidad PWM dinámico</strong> según distancia al obstáculo.</p>
</li>
<li data-start="10927" data-end="10985">
<p data-start="10930" data-end="10985">Desarrollar una <strong data-start="10946" data-end="10982">aplicación móvil multiplataforma</strong>.</p>
</li>
<li data-start="10986" data-end="11071">
<p data-start="10989" data-end="11071">Integrar <strong data-start="10998" data-end="11044">persistencia de datos (InfluxDB + Grafana)</strong> para análisis histórico.</p>
</li>
<li data-start="11072" data-end="11147">
<p data-start="11075" data-end="11147">Añadir un <strong data-start="11085" data-end="11105">módulo ESP32-CAM</strong> para streaming de video en tiempo real.</p>
</li>
<li data-start="11148" data-end="11202">
<p data-start="11151" data-end="11202">Ampliar la <strong data-start="11162" data-end="11199">detección con sensores IR o LIDAR</strong>.</p>
</li>
<li data-start="11203" data-end="11281">
<p data-start="11206" data-end="11281">Optimizar el manejo de memoria y tareas concurrentes mediante <strong data-start="11268" data-end="11280">FreeRTOS</strong>.</p>
</li>
</ol>
<hr data-start="11283" data-end="11286">
<h2 data-start="11288" data-end="11316">🧾 Conclusiones Generales</h2>
<p data-start="11318" data-end="11557">El proyecto <strong data-start="11330" data-end="11347">Carro IoT 2WD</strong> logra consolidar una arquitectura IoT completa con comunicación <strong data-start="11412" data-end="11445">segura, eficiente y escalable</strong>, cumpliendo los objetivos académicos de diseño, implementación y validación de sistemas embebidos conectados.</p>
<p data-start="11559" data-end="11836">La integración entre el hardware físico, la comunicación cifrada y la interfaz web representa un modelo funcional aplicable a <strong data-start="11685" data-end="11758">entornos de automatización, robótica educativa y domótica inteligente</strong>.<br data-start="11759" data-end="11762">
Desde la perspectiva de Ingeniería Informática, el sistema destaca por su:</p>
<ul data-start="11838" data-end="12121">
<li data-start="11838" data-end="11915">
<p data-start="11840" data-end="11915">Aplicación práctica de los <strong data-start="11867" data-end="11912">protocolos de red IoT (HTTP + MQTT + TLS)</strong>.</p>
</li>
<li data-start="11916" data-end="11965">
<p data-start="11918" data-end="11965">Diseño modular con posibilidad de ampliación.</p>
</li>
<li data-start="11966" data-end="12049">
<p data-start="11968" data-end="12049">Adopción de <strong data-start="11980" data-end="12019">principios de seguridad informática</strong> en la capa de comunicación.</p>
</li>
<li data-start="12050" data-end="12121">
<p data-start="12052" data-end="12121">Interfaz gráfica intuitiva y eficiente para control en tiempo real.</p>
</li>
</ul>
<p data-start="12123" data-end="12366">Este proyecto demuestra la viabilidad técnica del uso de <strong data-start="12180" data-end="12216">microcontroladores de bajo costo</strong> en entornos distribuidos de alta confiabilidad, aplicando conceptos fundamentales de <strong data-start="12302" data-end="12365">computación embebida, redes seguras y sistemas ciberfísicos</strong>.</p>
<hr data-start="12368" data-end="12371">
<h2 data-start="12373" data-end="12386">👥 Autores</h2>
<p data-start="12388" data-end="12554"><strong data-start="12388" data-end="12415">Santiago Bazzani Rincón</strong><br data-start="12415" data-end="12418">
<strong data-start="12418" data-end="12445">Juan David Henao Osorio</strong><br data-start="12445" data-end="12448">
Facultad de Ingeniería – Universidad de La Sabana<br data-start="12497" data-end="12500">
<strong data-start="12500" data-end="12513">Programa:</strong> Ingeniería Informática<br data-start="12536" data-end="12539">
<strong data-start="12539" data-end="12547">Año:</strong> 2025</p>
<!--EndFragment-->
</body>
</html>