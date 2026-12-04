# Gestor de Notas Universitarias

---

El Sistema de Gestión Escolar es una aplicación diseñada para facilitar la administración y organización de las actividades académicas de una institución educativa. Permite gestionar los perfiles de los usuarios, sus roles y permisos, así como organizar materias, profesores, estudiantes, horarios y secciones.

El sistema contempla cuatro tipos de usuarios: Organización, Administrador, Profesor y Estudiante, cada uno con diferentes niveles de acceso y funcionalidades. Además, permite gestionar calificaciones, observaciones académicas y estados de los usuarios, así como establecer comunicación privada entre los miembros de la institución mediante un sistema de mensajería interna.

Su objetivo principal es centralizar la información académica y administrativa, facilitar la comunicación y mejorar la organización de los procesos de la institución educativa.

### Pantallas modeladas

1. Inicio de sesión.
2. Recuperación de contraseña de la organización.
3. Registro de una nueva organización.
4. Recuperación de contraseña de usuario.
5. Apartado de perfil de la organización.
6. Creación de un nuevo perfil.
7. Lista de perfiles.
8. Apartado de perfil de usuario.
9. Lista de materias.

---

#### 1. Inicio de sesión

![Inicio de sesión](<Historia_ Inicio de sesión para la organización.png>)

Esta será la pantalla principal del sistema. Tanto la organización como los demás usuarios deberán ingresar sus credenciales en esta pantalla para acceder a sus respectivas cuentas.

En caso de que la organización todavía no se encuentre registrada, tendrá la opción de crear una nueva cuenta mediante el enlace **Registrar una nueva organización**, ubicado en la parte inferior de la pantalla.

De esta manera, el usuario podrá distinguir entre iniciar sesión con una cuenta existente y registrar una organización nueva.

#### 2. Recuperación de contraseña de la organización

![Recuperación de contraseña](<Historia_ Recuperación de cuenta de organización.png>)

Al presionar la opción **No recuerdo mi contraseña**, disponible desde la pantalla de inicio de sesión, el usuario será dirigido a esta pantalla, donde deberá introducir el correo electrónico asociado a su cuenta.

Este primer paso es compartido por los distintos tipos de cuenta. El sistema identificará si el correo pertenece a una organización o a un usuario y lo dirigirá al procedimiento de recuperación correspondiente.

![Confirmación de envío del correo](<Historia_ Recuperación de cuenta de organización (1).png>)

Si el sistema identifica que el correo pertenece a una organización, el usuario será dirigido a esta pantalla, donde se le notificará que se ha enviado un correo electrónico con las instrucciones necesarias para restablecer su contraseña.

![Correo de recuperación](<Mail recuperacion.png>)

La dirección de correo electrónico registrada en la organización recibirá este mensaje en su bandeja de entrada. Desde allí, el propietario podrá iniciar el proceso de cambio de contraseña mediante el enlace proporcionado.

![Restablecimiento de contraseña](<Historia_ Inicio de sesión para la organización (1).png>)

Al presionar el enlace de recuperación incluido en el correo, el usuario será dirigido a esta pantalla, donde deberá introducir y confirmar su nueva contraseña. Una vez que ambas contraseñas coincidan y cumplan los criterios de seguridad establecidos, podrá continuar con el proceso.

![Confirmación del cambio de contraseña](<Historia_ Recuperación de cuenta de organización (2).png>)

Después de validar que la nueva contraseña cumple con los requisitos de seguridad, el sistema mostrará esta última pantalla para confirmar que el cambio se ha realizado correctamente.

Desde aquí, el usuario tendrá la opción de regresar a la pantalla de inicio de sesión e ingresar sus credenciales actualizadas.

#### 3. Registro de una nueva organización

![Registro de organización](<Historia_ Registro de una nueva organización.png>)

Si la organización todavía no se encuentra registrada, podrá iniciar el proceso de creación de una cuenta al presionar el enlace **Registrar una nueva organización**, ubicado en la pantalla de inicio de sesión.

Al hacerlo, será dirigida a esta pantalla, donde podrá introducir los datos necesarios para registrarse. El sistema verificará que el correo electrónico y el nombre de la organización no se encuentren registrados previamente.

En caso de haber accedido a esta pantalla por error o de contar ya con una cuenta, el usuario tendrá disponible un mensaje en la parte inferior que le permitirá regresar a la pantalla de inicio de sesión.

#### 4. Recuperación de contraseña de usuario

![Recuperación de contraseña de usuario](<Historia_ Recuperación de cuenta de organización (3)-1.png>)

Los usuarios que no pertenezcan a una cuenta de organización también iniciarán el proceso de recuperación desde la opción **No recuerdo mi contraseña**, ubicada en la pantalla de inicio de sesión.

Para ello, deberán introducir el correo electrónico asociado a su perfil.

![Solicitud de recuperación de contraseña](<Historia_ Recuperación de cuenta de organización (4).png>)

Si el sistema identifica que el correo pertenece a un usuario y no a una organización, este será dirigido a esta pantalla.

Aquí se le notificará que se ha enviado una solicitud de recuperación de contraseña a un superior correspondiente a su posición dentro de la jerarquía del sistema. Dicho superior podrá aprobar o rechazar la solicitud.

#### 5. Apartado de perfil de la organización

![Menú de perfil](<image.png>)

Al iniciar sesión como **Organización**, el propietario podrá visualizar, en la esquina superior derecha de la pantalla, su fotografía de perfil junto a un icono de flecha.

Al presionar este elemento, se desplegará un menú con diferentes apartados a los que podrá acceder en cualquier momento. Este menú permanecerá disponible durante la navegación por las demás pantallas del sistema.

![Apartado de perfil de la organización](<Historia_ Apartado de perfil de la organización.png>)

Al seleccionar la opción **Perfil** dentro del menú desplegable, el usuario será dirigido a esta pantalla, donde podrá consultar la información correspondiente a su cuenta y modificar determinados datos, como el nombre de la organización, el correo electrónico y la contraseña.

#### 6. Creación de un nuevo perfil

![Creación de perfiles](<Historia_ Creación de perfiles de usuario agregar.png>)

Al seleccionar el apartado **Perfiles** desde el menú de navegación, el usuario será dirigido a una sección que contará con dos opciones principales: crear un nuevo perfil y consultar los perfiles existentes.

La primera opción permitirá crear un nuevo perfil mediante un formulario en el que se podrán introducir los datos correspondientes, como el nombre, el apellido y la tanda a la que estará destinado el usuario.

Esta pantalla corresponderá a la pestaña **Nuevo perfil**, desde la cual se podrá iniciar el proceso de registro de un usuario.

#### 7. Lista de perfiles

![Lista de perfiles](<Historia_ Creación de perfiles de usuario revisar.png>)

La segunda opción del apartado **Perfiles** permitirá consultar todos los perfiles existentes dentro de la organización.

Esta pantalla contará con filtros basados en los roles de los usuarios, facilitando la búsqueda y localización de un perfil específico.

Para cambiar entre la creación de perfiles y la consulta de los ya existentes, el apartado contará con dos botones ubicados en la parte superior de la pantalla. Al seleccionar cualquiera de ellos, se mostrará la pestaña correspondiente: **Nuevo perfil** o **Lista de perfiles**.

#### 8. Apartado de perfil de usuario

![Apartado de perfil de usuario](<Historia_ Apartado de perfil de la organización (1).png>)

Al acceder al apartado **Perfil** desde el menú de navegación, los usuarios encontrarán una pantalla con opciones más limitadas que las disponibles para la organización.

En este apartado, los estudiantes podrán modificar su fotografía de perfil y sus preferencias de apariencia. Además, tendrán la posibilidad de solicitar un cambio de contraseña para su cuenta.

#### 9. Lista de materias

![Lista de materias](<Historia_ Creación de perfiles de usuario revisar (1).png>)

El apartado de materias contará con una lista de las materias disponibles y herramientas para facilitar su búsqueda y organización.

El usuario podrá ordenar los resultados por nombre, antigüedad o tanda. También dispondrá de un buscador que permitirá localizar elementos mediante datos como el nombre, el identificador, la tanda o la materia.

De esta manera, el estudiante podrá encontrar con mayor facilidad la información que está buscando.