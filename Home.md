# Trunk-Based Development  

**Trunk-Based Development** es una estrategia donde todos los desarrolladores trabajan sobre una única rama principal (`trunk`), integrando cambios de manera frecuente en lugar de mantener ramas separadas por mucho tiempo. Esto reduce la acumulación de cambios pendientes y la posibilidad de conflictos grandes, facilitando la integración y el despliegue continuo.  

Al evitar fusiones extensas, se minimiza el uso de herramientas avanzadas para resolver conflictos y se mantiene el código siempre en un estado estable y listo para producción. Es una práctica común en entornos **DevOps**, donde la rapidez en la entrega de software es clave.  

Opté por esta estrategia porque simplifica el control del código y evita problemas derivados de ramas largas. Mantener una integración constante mejora el flujo de trabajo y reduce la necesidad de correcciones complejas, permitiendo un desarrollo más eficiente y predecible.  

---

# Comandos de Resolución de Conflictos  

Los siguientes comandos de Git permiten manejar conflictos que pueden surgir al fusionar cambios en un repositorio:  

- ```git merge --abort```  
  Cancela una fusión en curso y devuelve el repositorio a su estado previo.  

- ```git reset```  
  Dependiendo de la opción utilizada (`--soft`, `--mixed`, `--hard`), permite deshacer cambios en el área de staging o eliminar commits del historial.  

- ```git log --merge```  
  Muestra los commits que están generando conflictos, facilitando su análisis y resolución.  

Estos comandos me llamaron la atención porque son esenciales para manejar problemas en Git sin comprometer la estabilidad del código. Aunque **Trunk-Based Development** minimiza la necesidad de resolver conflictos complejos, es importante dominar estas herramientas para cuando sean necesarias.  
