##  Primera parte: **Conexiones **desde** _Salesforce_ **hacia** el _Portal Estudiantes V2_**

Los Endpoints del Portal Estudiantes V2 que serán usados por el equipo de salesforce requieren de **autenticación** por medio de usuario y contraseña. Este usuario tiene un perfil que le permite realizar acciones **_limitadas_** sobre las tablas relacionadas a los dominios Usuarios y Enrolamientos.

> **Las credenciales serán entregadas al equipo directamente**

## ¿Cómo autenticar? 
Realizar una petición **http** con el método **POST** al endpoint `"URL_TBD"/v1/auth/sign-in`, cuyo cuerpo será un JSON y tendrá la siguiente estructura:

***

### Request
**Headers**
> Content-Type : application/json

**Body**

` {"email":"email_tobedisclosed","password":"secret_tobedisclosed"}`

### Response

La respuesta será en la forma de un JSON. **El equipo** debe almacenar los valores que reciben en los campos **token** y **refresh_token**, con el objetivo de minimizar la cantidad de autenticaciones en el portal. El equipo contará con un JSON Web Token que le brindará acceso a los endpoints de este documento sin necesidad de solicitar uno nuevamente después de vencerse, la expiración de este token se ha definido a **_30 días_**


## ¿Cómo refrescar/extender Token?

Petición **http** con el método **POST** al endpoint `"URL_TBD"/v1/auth/refresh`, cuyo cuerpo será un JSON y tendrá la siguiente estructura:

***

### Request
**Headers**
> Content-Type : application/json

**Body**

` {"refresh_token":"token_generated"}`

## ¿Cómo crear un usuario en la plataforma?

Petición **http** con el método **POST** al endpoint `"URL_TBD"/graphql`, cuyo cuerpo será un STRING y tendrá la siguiente estructura:

***

### Request
**Headers**
> Authorization: Bearer "JWT_tobeobtained"

**Body**

`"mutation { createUser(createUserInput:{ name: "", email: ""}) { id name email } }"`

### Response
**Payload**

Como respuesta el equipo de salesforce recibira un JSON con la siguiente estructura:


## ¿Cómo realizar un enrolamiento de un usuario?

Petición **http** con el método **POST** al endpoint `"URL_TBD"/graphql`, cuyo cuerpo será un STRING y tendrá la siguiente estructura:

***

### Request
**Headers**
> Authorization: Bearer "JWT_tobeobtained"

**Body**

`"mutation { enrollUser(enrollUserInput:{ cohortId: "", referrerCode: "", roleInCohort: STUDENT, userId: ""})} "`

### Response
**Payload**

Como respuesta el equipo de salesforce recibira un JSON con la siguiente estructura:

## ¿Cómo realizar un desenrolamiento de un usuario?

Petición **http** con el método **POST** al endpoint `"URL_TBD"/graphql`, cuyo cuerpo será un STRING y tendrá la siguiente estructura:

***

### Request
**Headers**
> Authorization: Bearer "JWT_tobeobtained"

**Body**

`"mutation { enrollUser(enrollUserInput:{ cohortId: "", referrerCode: "", roleInCohort: STUDENT, userId: ""})} "`

### Response
**Payload**

Como respuesta el equipo de salesforce recibira un JSON con la siguiente estructura:

## ¿Cómo pausar el enrolamiento de un usuario?

Petición **http** con el método **POST** al endpoint `"URL_TBD"/graphql`, cuyo cuerpo será un STRING y tendrá la siguiente estructura:

***

### Request
**Headers**
> Authorization: Bearer "JWT_tobeobtained"

**Body**

`"mutation { enrollUser(enrollUserInput:{ cohortId: "", referrerCode: "", roleInCohort: STUDENT, userId: ""})} "`

### Response
**Payload**

Como respuesta el equipo de salesforce recibira un JSON con la siguiente estructura:


## ¿Cómo reanudar el enrolamiento de un usuario?

Petición **http** con el método **POST** al endpoint `"URL_TBD"/graphql`, cuyo cuerpo será un STRING y tendrá la siguiente estructura:

***

### Request
**Headers**
> Authorization: Bearer "JWT_tobeobtained"

**Body**

`"mutation { enrollUser(enrollUserInput:{ cohortId: "", referrerCode: "", roleInCohort: STUDENT, userId: ""})} "`

### Response
**Payload**

Como respuesta el equipo de salesforce recibira un JSON con la siguiente estructura:




