<template lang="pug">
.curso-main-container.pb-3
  BannerInterno
  .container.tarjeta.tarjeta--blanca.p-4.p-md-5.mb-5
    .titulo-principal.color-acento-contenido
      .titulo-principal__numero
        span 2
      h1 Quejas y ética con IA 

    img(src="@/assets/curso/tema2/1.png", alt="", data-aos="zoom-in-down")  
    .row.justify-content-center.z-2
      .col-lg-10.p-4
        div.banner-text.shadow.bg-terciario-t10
          p.mb-0 La integración de inteligencia artificial en la gestión de quejas transforma los procesos de atención al cliente al combinar eficiencia operativa con análisis predictivo y monitoreo emocional. Sin embargo, su implementación exige criterios éticos sólidos que garanticen privacidad, equidad y transparencia. La tecnología no reemplaza la responsabilidad organizacional; la fortalece cuando se utiliza bajo protocolos claros, medibles y supervisados por talento humano capacitado. 
    
    separador

    #t_2_1.titulo-segundo.color-acento-contenido(data-aos="flip-up")
      h2 2.1 Resolución de problemas y escalamiento 

    .row.justify-content-center.align-items-center.mb-4.mb-lg-5.z-2
      .col-lg-8
        p La resolución de problemas con IA consiste en la capacidad de sistemas automatizados —como #[em chatbots], asistentes virtuales y algoritmos de decisión— para identificar, clasificar y gestionar inconvenientes del cliente en tiempo real. Estos sistemas procesan datos históricos, palabras clave, patrones de comportamiento y niveles de urgencia para ofrecer soluciones estandarizadas o activar protocolos específicos. 
        .bg-primario-p5.rounded-4.p-4.py-3.mb-3
          p.mb-0 El escalamiento es el proceso mediante el cual los casos complejos, críticos o con alta carga emocional se transfieren a un asesor humano. Esta transferencia debe realizarse con historial completo, contexto del caso y recomendaciones generadas por la IA, garantizando continuidad en la experiencia, reducción de reprocesos y mayor percepción de acompañamiento. 
        p.mb-0 Generalmente, este proceso comprende las siguientes etapas: 
      .col-sm-8.col-lg-4.d-none.d-lg-block
        figure
          img(data-aos="fade-down-right", src="@/assets/curso/tema2/2.png", alt="")
    
    .fullwidth-bg.fullwidth-bg--1
    .fullwidth-bg.fullwidth-bg--2
    .titulo-sexto.color-acento-contenido.mb-4.z-2
      h5 Figura 2.
      span Etapas de resolución de problemas y escalamiento 
    img.mb-4.d-sm-none(data-aos="fade-up", src="@/assets/curso/tema2/3-mob.svg", alt="La figura representa el ciclo de atención al cliente apoyado por inteligencia artificial, desde la recepción de una solicitud hasta su cierre y seguimiento. Muestra cómo la IA interviene en diferentes momentos para organizar y analizar las interacciones, proporcionar respuestas, identificar situaciones que requieren atención especializada y facilitar la participación de asesores humanos. El proceso se presenta de manera continua, destacando la integración entre tecnología y atención humana para mejorar la gestión y experiencia del cliente. ")
    img.mb-4.d-none.d-sm-block.z-2(data-aos="fade-up", src="@/assets/curso/tema2/3.svg", alt="La figura representa el ciclo de atención al cliente apoyado por inteligencia artificial, desde la recepción de una solicitud hasta su cierre y seguimiento. Muestra cómo la IA interviene en diferentes momentos para organizar y analizar las interacciones, proporcionar respuestas, identificar situaciones que requieren atención especializada y facilitar la participación de asesores humanos. El proceso se presenta de manera continua, destacando la integración entre tecnología y atención humana para mejorar la gestión y experiencia del cliente. ")

    .row.justify-content-center.align-items-center.mb-4.mb-lg-5.z-2
      .col-lg-8
        p En comercio electrónico, un #[em chatbot] puede ofrecer solución inmediata ante un retraso logístico. Si el cliente expresa frustración reiterada, el sistema activa el escalamiento automático y transfiere el caso con trazabilidad completa. En el sector financiero, reclamos por cargos indebidos pueden resolverse inicialmente con validación automática; no obstante, si el sistema detecta tono de molestia o riesgo reputacional, el caso se asigna a un especialista con recomendaciones de mitigación. 
        .bg-primario-p5.rounded-4.p-4.py-3.mb-3
          p.mb-0 Empresas como Amazon y BBVA han integrado este tipo de flujos híbridos donde la automatización reduce carga operativa y el talento humano interviene estratégicamente en situaciones sensibles. 
        p.mb-0 El valor estratégico no está solo en automatizar, sino en diseñar reglas claras de decisión. Un flujo bien estructurado reduce tiempos, mejora indicadores de satisfacción y disminuye abandono del servicio. Además, permite generar métricas como tasa de resolución en primer contacto, tiempo promedio de respuesta y porcentaje de casos escalados. 
      .col-sm-8.col-lg-4.d-none.d-lg-block
        figure
          img(data-aos="fade-down-right", src="@/assets/curso/tema2/4.png", alt="")


    .row.justify-content-center.z-2
      .col-xl-10
        .tarjeta.bg-terciario.p-4.py-3
          .row.justify-content-around.align-items-center
            .col-3.col-sm-2.position-relative.d-none.d-lg-block
              figure
                img(src="@/assets/curso/tema1/27.png")
            .col
              .row.justify-content-between.align-items-center
                .col.mb-3.mb-sm-0
                  h4.mb-1 Cómo la automatización con ARP (Automatización Robótica de Procesos) e Inteligencia Artificial transforma la gestión de PQRS.
                  p.mb-0 La siguiente lectura explica cómo la inteligencia artificial y la automatización optimizan la recepción, clasificación, gestión y seguimiento de peticiones, quejas, reclamos y solicitudes, fortaleciendo la eficiencia del servicio y la experiencia del usuario. 
                .col-sm-auto
                  a.boton.color-acento-botones(href="https://www.imadatech.com/blog/rpa-ia-pqrs-secretaria-movilidad-cali/" target="_blank")
                    span Ir al recurso
                    i.fas.fa-file-download

    separador

    #t_2_2.titulo-segundo.color-acento-contenido(data-aos="flip-up")
      h2 2.2 Privacidad, sesgos y transparencia 

    .fullwidth-bg.fullwidth-bg--1
    .row.justify-content-center.align-items-center.mb-4.mb-lg-5.z-2
      .col-sm-8.col-lg-4
        figure
          img.mb-4.mb-lg-0(src="@/assets/curso/tema2/5.png", alt="" data-aos="zoom-in-down")
      .col-lg-8
        p La implementación de IA en atención al cliente debe sustentarse en principios éticos. La privacidad implica proteger datos personales mediante protocolos de seguridad y cumplimiento normativo. La equidad exige evitar sesgos algorítmicos que puedan afectar decisiones comerciales o trato diferencial. La transparencia requiere informar al usuario cuando interactúa con un sistema automatizado y explicar sus alcances y limitaciones. 
        .bg-terciario-t10.rounded-4.p-4.py-3.mb-3
          p.mb-0 Si estos principios no se aplican, la automatización puede generar desconfianza en los clientes, problemas legales y daños en la reputación de la empresa. La inteligencia artificial debe utilizarse con responsabilidad, garantizando claridad en el manejo de datos y supervisión humana en las decisiones automatizadas. Una implementación ética fortalece la confianza y protege tanto a la organización como al usuario. 
        p.mb-0 A continuación, se presentan algunas buenas prácticas éticas que orientan el uso responsable de la inteligencia artificial en los procesos de atención al cliente: 

    .row.justify-content-center.align-items-center.mb-4.mb-lg-5.z-2
      .col-lg-8
        .bg-slider.p-4.z-2.rounded-1
          SlyderA(tipo="b")
            .tarjeta.tarjeta--blanca.p-lg-4.rounded-4.p-lg-5
              h5.mb-4 Consentimiento informado 
              p.mb-0 Comunicar al cliente, de manera clara y comprensible, cuándo y para qué se recopilan o utilizan sus datos mediante sistemas de IA. 
              p.mb-0 #[strong Ejemplo]: informar al usuario que sus interacciones podrán analizarse para personalizar y mejorar el servicio. 
            .tarjeta.tarjeta--blanca.p-lg-4.rounded-4.p-lg-5
              h5.mb-4 Protección de datos 
              p.mb-0 Aplicar medidas para garantizar la privacidad, seguridad y uso adecuado de la información personal durante su recopilación, almacenamiento y procesamiento. 
              p.mb-0 #[strong Ejemplo]: restringir el acceso a los datos personales únicamente al personal y sistemas autorizados. 
            .tarjeta.tarjeta--blanca.p-lg-4.rounded-4.p-lg-5
              h5.mb-4 Detección de sesgos 
              p.mb-0 Revisar los resultados de la IA para identificar y corregir patrones que puedan generar respuestas o decisiones injustificadamente desfavorables para determinados usuarios. 
              p.mb-0 #[strong Ejemplo]: evaluar periódicamente si un sistema prioriza solicitudes de forma desigual por características irrelevantes del cliente. 
            .tarjeta.tarjeta--blanca.p-lg-4.rounded-4.p-lg-5
              h5.mb-4 Transparencia 
              p.mb-0 Informar al cliente cuando interactúa con IA y explicar, de manera comprensible, cómo interviene esta tecnología en el proceso de atención. 
              p.mb-0 #[strong Ejemplo]: un asistente virtual se identifica como sistema automatizado y ofrece la posibilidad de contactar a un asesor. 
            .tarjeta.tarjeta--blanca.p-lg-4.rounded-4.p-lg-5
              h5.mb-4 Registro de decisiones 
              p.mb-0 Conservar evidencia de las acciones y decisiones relevantes realizadas o apoyadas por la IA para facilitar seguimiento, revisión y trazabilidad. 
              p.mb-0 #[strong Ejemplo]: registrar cuándo un sistema clasificó un reclamo como prioritario y posteriormente lo transfirió a un asesor especializado. 
      .col-sm-6.col-lg-4.d-none.d-lg-block
        figure
          img.mb-4.mb-lg-0(src="@/assets/curso/tema2/6.png", alt="" data-aos="zoom-in-down")

    .row.justify-content-center.align-items-center.mb-4.z-2
      .col-sm-8.col-lg-4
        figure
          img.mb-4.mb-lg-0(src="@/assets/curso/tema2/7.png", alt="" data-aos="zoom-in-down")
      .col-lg-8
        p.mb-md-3 Una entidad financiera que implementa #[em chatbot] para consultas de saldo debe asegurar cifrado de datos y verificación humana en recomendaciones sensibles, como inversiones o créditos. Esto evita decisiones sesgadas por edad, género o perfil socioeconómico. Organizaciones tecnológicas como IBM han desarrollado soluciones de análisis responsable de datos que incluyen monitoreo de sesgos y gobernanza algorítmica. 
        .bg-contenido-a10.rounded-4.p-3.py-1.py-md-2.mb-0
          p En este contexto, organismos internacionales como la UNESCO y la Organización para la Cooperación y el Desarrollo Económicos han establecido lineamientos orientados a promover una IA centrada en el ser humano, basada en la equidad, la aplicabilidad y la rendición de cuentas. Estos referentes sirven de base para estructurar buenas prácticas que minimicen riesgos legales y reputacionales en entornos empresariales. 

    .row.justify-content-center.align-items-center.mb-4.mb-lg-5.z-2
      .col-lg-7
        p Sitio oficial en español de la UNESCO, organismo de las Naciones Unidas que promueve la educación, la ciencia, la cultura y la comunicación a nivel mundial. 
        .bg-secundario-s5.rounded-4.p-4.py-3.mb-3
          p.mb-0 La integración de IA en la atención al cliente debe unir eficiencia tecnológica y responsabilidad ética. Un modelo adecuado permite automatizar procesos sin descuidar la transparencia, la protección de datos y la supervisión humana. 
        p.mb-4.mb-lg-0 A continuación, se describe un flujo operativo que articula tecnología y ética organizacional: 
      .col-sm-8.col-lg-5
        figure
          img(data-aos="fade-down-right", src="@/assets/curso/tema2/8.png", alt="")
    
    .titulo-con-imagen.mb-5.z-2(data-aos="fade-right")
      .titulo-con-imagen__fondo
        img.titulo-con-imagen__imagen(src="@/assets/curso/common/title-icon.png")
        h3.titulo-con-imagen__texto Integración práctica: flujos y ética 

    p.mb-4 Un modelo integral combina eficiencia tecnológica con responsabilidad organizacional: 

    .row.justify-content-center.align-items-center.mb-4.mb-lg-5.z-2
      .col-sm-6.d-none.d-lg-block
        figure
          img.mb-4.mb-lg-0(src="@/assets/curso/tema2/9.png", alt="" data-aos="zoom-in-down")
      .col-lg-6
        .bg-slider.p-4.z-2.rounded-1
          SlyderA(tipo="b")
            .tarjeta.tarjeta--blanca.p-lg-4.rounded-4.p-lg-5
              p.mb-0 #[strong a.] El cliente inicia interacción con asistente virtual. 
            .tarjeta.tarjeta--blanca.p-lg-4.rounded-4.p-lg-5
              p.mb-0 #[strong b.] La IA responde consultas básicas y analiza tono emocional. 
            .tarjeta.tarjeta--blanca.p-lg-4.rounded-4.p-lg-5
              p.mb-0 #[strong c.] Si detecta inconformidad o complejidad activa escalamiento. 
            .tarjeta.tarjeta--blanca.p-lg-4.rounded-4.p-lg-5
              p.mb-0 #[strong d.] Los datos se gestionan bajo protocolos de privacidad. 
            .tarjeta.tarjeta--blanca.p-lg-4.rounded-4.p-lg-5
              p.mb-0 #[strong e.] El cliente es informado sobre uso de IA. 
            .tarjeta.tarjeta--blanca.p-lg-4.rounded-4.p-lg-5
              p.mb-0 #[strong f.] El caso se cierra con retroalimentación y registro trazable. 

    .fullwidth-bg.fullwidth-bg--2
    .titulo-con-imagen.mb-5.z-2(data-aos="fade-right")
      .titulo-con-imagen__fondo
        img.titulo-con-imagen__imagen(src="@/assets/curso/common/title-icon.png")
        h3.titulo-con-imagen__texto Beneficios estratégicos 

    .row.justify-content-center.align-items-stretch.mb-4.mb-lg-5.z-2
      .col-sm-6.col-lg-3.mb-4.mb-lg-0
        .bg-terciario.rounded-4.p-4.py-3.h-100
          p.mb-0.text-center Atención rápida sin sacrificar calidad humana  
      .col-sm-6.col-lg-3.mb-4.mb-lg-0
        .bg-terciario.rounded-4.p-4.py-3.h-100
          p.mb-0.text-center Protección de información y cumplimiento normativo 
      .col-sm-6.col-lg-3.mb-4.mb-sm-0
        .bg-terciario.rounded-4.p-4.py-3.h-100
          p.mb-0.text-center Reducción de errores y decisiones injustas
      .col-sm-6.col-lg-3
        .bg-terciario.rounded-4.p-4.py-3.h-100
          p.mb-0.text-center Mejora continua basada en métricas verificables

    .titulo-sexto.color-acento-contenido.mb-4.z-2
      h5 Figura 3.
      span Integración práctica: flujos y ética 
    img.mb-4.z-2(data-aos="fade-up", src="@/assets/curso/tema2/10.svg", alt="La figura representa un flujo práctico de atención al cliente que integra el uso de inteligencia artificial con principios éticos. Muestra cómo la tecnología participa durante la interacción para responder, analizar y gestionar solicitudes, manteniendo la posibilidad de intervención humana cuando sea necesaria. Además, destaca la importancia de informar al cliente, proteger sus datos y conservar registros del proceso, promoviendo una atención responsable, transparente, segura y trazable. ")

</template>

<script>
export default {
  name: 'Tema2',
  data: () => ({
    // variables de vue
  }),
}
</script>

<style lang="sass"></style>
