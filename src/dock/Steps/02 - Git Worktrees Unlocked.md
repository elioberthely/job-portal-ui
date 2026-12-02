

Video 25 - 4:00

1) Ya habiendo creado 2 defectos diferentes en github, procedemos a correr un proyecto asi

   ### claude --worktree fix/terms-of-service-hover-tooltip

2) Comprobamos que el folder se creo en la raiz

    /.claude/worktrees/fix+terms-of-service-hover-tooltip

3) Ahora creamos para el otro

    ### claude --worktree fix/privacy-policy-hover-tooltip


4) debemos tener 2 sesiones independientes 



Video 25 -  4:50
5) Una vez que ya nos cercioramos de que tenemos las 2 sesiones

    ### procedemos a indicarle a la sesion 1 () que issue va a atender



Video 25 - 5:55
6) Ya termino de realizar la tarea Terms of Service

    ### le decimos

    "I am good with the fix. continue with the next steps"


Video 25 - 6:15
7) Ya termino de realizar la tarea Privacy Policy Hover

    ### le decimos

    "I am good with the fix. continue with the next steps"



8) Abrimos los  PR que nos genero

    ### una vez que ya abrimos ambos podemos decir que tenemos todo bien hasta el momento


9) Corremos el texto 

    ### review the pr 7

    eso es lo que haria el team lead, para verificar de que se trata 


Video 25 - 8:00
10) Aprueba los 2 PR

    ## SELECCIONAMOS "SQUASH AND MERGE"


11) En este caso me aparecio un error al sincronizar 

    le pedi a claude en el branch  fix/footer-terms-of-service-tooltip


Video 25 - 8:45
12) Le pido que elimine ambos worktrees locales, por que ya hicimos el merge en github

    
    ### remove worktrees

13) Nos cercioramos y vemos que ya no hay ninguna carpeta en worktrees

14) HAcemos pull pidiendole a claude para actualizar cambios locales

