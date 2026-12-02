
Video 21 - 00:20
1) Descargamos el proyecto que propone el curso 
    ### corre el proyecto y lo revisa solamente no hace nada mas



Video 23 - 2:00
2) Revisa el archivo claude.md que tiene las instrucciones



Video 24 - 00:40    -   01:15
3) Detecta el error que vamos a corregir
 
    ### en este caso el error es el que cuando pone el mouse en COOKIE POLICY el tooltip no se muestra nada

    eso significa que vamos a continuacion a hacer algo para que eso suceda


Video 24 - 1:15
5) Genera en ***GITHUB*** un new issue. Esto significa ejemplo que el equipo de QA detecta un error y genera un issue. 
   ### New Issue

    Add a title 

    Inside the footer, when hover onto the "Cookie Policy" nothing being displayed. It should display some text regarding Cookie Policy

    <img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/9c4302a2-1c54-477f-a3c4-811fa8c3faf2" />


    Esto genera un numero de issue #2

    Una vez que ya tenemos ese numero de issue, nos vamos al proyecto y ejecutamos claude 

Video 24 -  02:00
6) Verificamos que estemos en el main branch

    git branch -----> debe regresar * main
    git pull  ------> 

Video 24 - 2:20
8) Ahora bien vamos a leer el numero de issue, para que claude evalue

    ### Read GitHub issue #2. I want a fix with a ToolTip which in sync with the website design, style. Investigate the codebase and tell me the root cause – which file, which method, and why it fails. Check whether the same    ###

Video 24 - 4:00
9) nos propone que va a hacer, como lo va a hacer, toda la logica y el codigo que crearia

    ### hasta el momento no hace nada, solo nos propone el plan para solucionar el bug ###




Video 24 - 4:45
9) ya que devolvio la evaluacion

    ### Aqui se lleva a cabo un cuestionario de 2 preguntas. 
   

    Pregunta 1)  Lo que procedemos a hacer es seleccionar 1 de las 2 opciones que nos da

    ### 1. Tooltip-only (Recommended)
        Keep links as-is (no href), just add the hover tooltip with explanatory text. Building real /privacy, /terms, /cookies pages is a bigger scope than this issue asks for.

    ### 2. Also add real pages/routes
        Additionally create placeholder route(s) and page component(s) so the links actually navigate somewhere, not just show a tooltip. Larger change.

    ###       seleccionamos la primera opcion solo queremos que nos cree el tooltip sin navegar a otras paginas (los otros links)
                                                         
    Privacy Policy          Terms of Service            Cookie Policy           Contact Us

        Aqui dijimos solo corrije el tooltip


    // Video 24 5:20
    Pregunta 2) Pregunta como lo quieres solucionar


        1. Tooltip-only (Recommended)
            Keep links as-is (no href), just add the hover tooltip with explanatory text. Building real /privacy, /terms, /cookies pages is a bigger scope than this issue asks for.
        2. Also add real pages/routes
            Additionally create placeholder route(s) and page component(s) so the links actually navigate somewhere, not just show a tooltip. Larger change.


    1) Solo crea el hover

    2)  Aqui la opcion 2 es si selecciono esta va a crear un routing para direccionar a otra pagina


Video 24 5:45 
10) Devuelve el plan que pretende ejecutar

    Donde confirma lo que va a hacer lo que va a cambiar todo a detalle, simplemente es te actualizo lo que pienso hacer como lo voy a hacer, que resultado voy a obtener

    Entonces no hacemos ni seleccionamos nada en si

    Solo ejecutamos el siguiente paso

11) Como nos gusto el plan que nos propuso y lo actualizo y todo quedo conforme lo esperado le vamos a mandar el siguiente prompt

    Este plam que le presentamos es basicamente

    ### No hagas commit
    ### No crees un PR directamente
    ### Voy a probar el cambio manualmente para cerciorarme que el resultado es el esperado

    // Video 24 7:55
    Enviamos el prompt de abajo

    ### 

        Plan looks good. Now create a branch off the latest main and Implement the fix following the conventions in CLAUDE.md. Do not start the application, do not test the changes, and do not hit any endpoint. I'll validate manually in the browser. Do not commit, push, or open a PR until I explicitly say so.



12) Como dijimos entramos aqui a una ventana donde vamos a probar la funcionalidad

    Cuando ya probamos la funcionalidad revisamos en 

    ### src control
        Vemos reflejado el cambio

// Video 24 - 8:50
13)  Aqui lo que sigue es que ejecutamos 
    ### git branch

    vemos que nos aparece * fix/footer-legal-link-tooltips

    en las instrucciones de claude.md establecimos como se va a comportar cuando sea un cambio, una actualizacion, bug, etc


// Video 24 - 9:50
14) Sube los cambios al repositorio
    ### revisamos los cambios en github
    ### aprobamos el PR




