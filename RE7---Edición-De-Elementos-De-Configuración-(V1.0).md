# Propósito
* verga wey

# Criterios de entrada
* Elemento de configuración a editar actualizado

# Tabla de especificación

<table>
    <tr>
        <td> 1. Obtener versión más reciente </td>
        <li> Nombre de la rama </li>
        <td> Hacer pull de la versión más reciente de la rama del elemento a editar </td>
        <td> Vacío </td>
    </tr>
    <tr>
        <td colspan="2"> 2. Hacer ediciones necesarias </td>
        <td> Vacío </td>
    </tr>
    <tr>
        <td> 3. Aseguramiento de versión </td>
        <td> Hacer nuevamente pull de la rama original del elemento para asegurar que se trabaja bajo la versión más reciente </td>
        <td> Vacío </td>
    </tr>
    <tr>
        <td> 4. Terminación </td>
        <td> 
            <ul>
                <li> Nombre del commit :v </li>
                <li> mensaje del commit </li>
                <li> Revisar estado de configuración del elemento (DÓNDE?) </li>
                <li> 
                    Si el elemento está en estado ESTÁTICO o forma parte de una baseline:
                    <ul>
                        <li> Hacer un pull request para el cambio </li>
                    </ul>
                </li>
                <li> 
                    Si el elemento está en estado CONTROLADO o está EN PROCESO DE CREACIÓN O MODIFICACIÓN por otra persona:
                    <ul>
                        <li> Hacer un pull request para el cambio </li>
                    </ul>
                </li>
                <li> 
                    Si el elemento está en estado DINÁMICO:
                    <ul>
                        <li> Hacer push de la rama </li>
                    </ul>
                </li>
            </ul>
        </td>
        <td> Vacío </td>
    </tr>
</table>

# Resultado
* Cambio en el historial y elemento actualizado (si el elemento a editar es dinámico o el elemento es controlado y el editor es autor del elemento)
* Petición de cambio (si el elemento a editar es estático o el elemento es controlado y el editor no es autor del elemento)