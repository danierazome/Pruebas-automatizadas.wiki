# Escenarios de pruebas diseñado y ejecutados con kraken

### Escenario: 01-Crear Post y rastrearlo con el buscador 

Given Se dirige a la página "http://localhost:2368/ghost/#/signin"  

When: Se ingresa email y password y se presiona el botón Sign in  

And: Se hace click en el botón + del Ítem Post del menú principal para crear nuevo post  

And:  Se ingresa el nombre del post "Primer Post"  

And: Se ingresa el cuerpo del post "Este es mi primer post"  

And: Se hace click en el botón publicar  

And: Se hace click en el botón continuar, revisión final  

And: Se hace click en el botón publicar post, ahora  

And: Se dirige a la página "http://localhost:2368/ghost/#/site"  

And: Se hace click en el botón buscar del menú lateral  

And: Se digita el título del post creado en el input desplegado "Primer Post"  

Then: Se hace click en ítem relacionado con el post encontrado por el titulo digitado 

 

### Escenario: 02- Crear Post y Eliminar post 

Given Se dirige a la página "http://localhost:2368/ghost/#/signin"   

When: Se ingresa email y password y se presiona el botón Sign in   

And: Se hace click en el botón + del Ítem Post del menú principal para crear nuevo post   

And:  Se ingresa el nombre del post "Segundo Post"   

And: Se ingresa el cuerpo del post "Este es mi segundo post"   

And: Se hace click en el botón publicar   

And: Se hace click en el botón continuar, revisión final   

And: Se hace click en el botón publicar post, ahora   

And: Se dirige a la página "http://localhost:2368/ghost/#/site"   

And: Se hace click en el botón buscar del menú lateral   

And: Se digita el título del post creado en el input desplegado "Segundo Post"   

And: Se hace click en ítem relacionado con el post encontrado por el titulo digitado  

And: Se hace click en el botón settings en la parte superior izquierda 

And: Se hace click en el botón Borrar post 

Then: Se hace click en el botón Borrar para confirmar el borrado 

### Escenario: 03- Buscar y editar post 

Given Se dirige a la página "http://localhost:2368/ghost/#/signin"   

When: Se ingresa email y password y se presiona el botón Sign in   

And: Se dirige a la página "http://localhost:2368/ghost/#/site"   

And: Se hace click en el botón buscar del menú lateral   

And: Se digita el título del post creado en el input desplegado "Primer Post"   

And: Se hace click en ítem relacionado con el post encontrado por el titulo digitado  

And: Se actualiza el nombre del post "Tercer post"  

And: Se actualiza el cuerpo del post "Este es mi tercer post"  

Then: Se hace click en el botón actualizar 

And Se dirige a la página "http://localhost:2368/ghost/#/site"   

 

### Escenario: 04-Crear Tag y rastrearlo con el buscador 

Given Se dirige a la página "http://localhost:2368/ghost/#/signin"  

When: Se ingresa email y password y se presiona el botón Sign in  

And: Se dirige a la página "http://localhost:2368/ghost/#/site"   

And: Se hace click en el ítem tag del menú lateral  

And: Se hace click en el botón New Tags 

And:  Se ingresa el nombre del tag "Tag número 1" 

And: Se hace click en el botón Guardar 

And: Se dirige a la página "http://localhost:2368/ghost/#/tags"  

And: Se hace click en el botón buscar del menú lateral  

And: Se digita el nombre del tag creado en el input desplegado "Tag número 1" 

Then: Se hace click en ítem relacionado con el tag encontrado por el nombre digitado 

 

### Escenario: 05-Crear Tag y eliminarlo 

Given Se dirige a la página "http://localhost:2368/ghost/#/signin"  

When: Se ingresa email y password y se presiona el botón Sign in  

And: Se dirige a la página "http://localhost:2368/ghost/#/site"   

And: Se hace click en el ítem tag del menú lateral  

And: Se hace click en el botón New Tags 

And:  Se ingresa el nombre del tag "Tag número 2" 

And: Se hace click en el botón Guardar 

And: Se dirige a la página "http://localhost:2368/ghost/#/tags"  

And: Se hace click en el botón buscar del menú lateral  

And: Se digita el nombre del tag creado en el input desplegado "Tag número 2" 

And: Se hace click en ítem relacionado con el tag encontrado por el nombre digitado 

And: Se hace click en el botón Borrar tag 

And: Se hace click en el botón borrar para confirmar el borrado 

Then: Se dirige a la página "http://localhost:2368/ghost/#/tags"   

 

### Escenario: 06- Buscar y editar Tag 

Given Se dirige a la página "http://localhost:2368/ghost/#/signin"   

When: Se ingresa email y password y se presiona el botón Sign in   

And: Se dirige a la página "http://localhost:2368/ghost/#/tags"   

And: Se hace click en el botón buscar del menú lateral   

And: Se digita el nombre del tag creado en el input desplegado "Tag número 1"   

And: Se hace click en ítem relacionado con el tag encontrado por el nombre digitado  

And: Se actualiza el nombre del tag " Tag número 3"  

And: Se hace click en el botón guardar 

And Se dirige a la página "http://localhost:2368/ghost/#/site"   

And: Se hace click en el botón buscar del menú lateral   

And: Se digita el nombre del tag actualizado en el input desplegado "Tag número 3"   

Then: Se hace click en ítem relacionado con el tag encontrado por el nombre digitado 

 

### Escenario: 07- Buscar post y asignarle un tag previamente creado 

Given Se dirige a la página "http://localhost:2368/ghost/#/signin"   

When: Se ingresa email y password y se presiona el botón Sign in   

And: Se dirige a la página "http://localhost:2368/ghost/#/site"   

And: Se hace click en el botón buscar del menú lateral   

And: Se digita el título del post creado en el input desplegado "Tercer Post"   

And: Se hace click en ítem relacionado con el post encontrado por el titulo digitado  

And: Se hace click en botón setting en la parte superior izquierda 

And: Se digita el nombre del Tag "Tag número 3" en el campo Tag 

And: Se selecciona el ítem del tag desplegado en el dropbox 

And: Se hace click en el botón actualizar 

Then Se dirige a la página "http://localhost:2368/ghost/#/site"   

 

### Escenario: 08- Buscar post y por tag 

Given Se dirige a la página "http://localhost:2368/ghost/#/signin"   

When: Se ingresa email y password y se presiona el botón Sign in   

And: Se dirige a la página " http://localhost:2368/ghost/#/posts?tag=tag-numero-3” 

Then: Se hace click en post encontrado 

 

### Escenario: 09- Buscar post y despublicarlo 

Given Se dirige a la página "http://localhost:2368/ghost/#/signin"   

When: Se ingresa email y password y se presiona el botón Sign in   

And: Se dirige a la página "http://localhost:2368/ghost/#/site"   

And: Se hace click en el botón buscar del menú lateral   

And: Se digita el título del post creado en el input desplegado "Tercer Post"   

And: Se hace click en ítem relacionado con el post encontrado por el titulo digitado  

And: Se hace click en botón despublicar 

And: Se hace click en botón despublicar, revertir  

And Se dirige a la página "http://localhost:2368/ghost/#/site"   

And Se hace click en el botón de la barra lateral Draft 

Then Se hace click en click en post previamente despublicado 

 

### Escenario: 10- Editar Información de perfil  

Given Se dirige a la página "http://localhost:2368/ghost/#/signin"   

When: Se ingresa email y password y se presiona el botón Sign in   

And: Se dirige a la página "http://localhost:2368/ghost/#/site"   

And: Se hace click en el avatar presente en el  menú lateral   

And: Se hace click en el avatar  item desplegado con nombre tu perfil 

And: Se actualiza el nombre del perfil 

Then: Se hace click en el botón guardar  

 
### Escenario: 11- Crear un nuevo miembro 
  Given: I navigate to page "http://localhost:2368/ghost/#/signin"

  And: I wait for 5 seconds

  When: I log in

  And: I wait for 5 seconds

  And: I navigate to page "http://localhost:2368/ghost/#/members"

  And: I wait for 2 seconds

  And: I click a button "Click on the new member option" 'a[href="#/members/new/"]'

  And: I wait for 3 seconds

  And: I fill with text a field "Fill Member Name" 'input[class="ember-text-field gh-input ember-view"]' "Jhon Doe"

  And: I wait for 3 seconds

  And: I fill with text a field "Fill Member Email" 'input[id="member-email"]' "test@test.com"

  And: I wait for 3 seconds

  And: I fill with text a field "Fill Member Email" 'textarea[id="member-note"]' "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. "

  And: I wait for 3 seconds

  And: I click a button "Click on save btn" 'button[class="gh-btn gh-btn-primary gh-btn-icon ember-view"]'

  And: I wait for 3 seconds

  And: I navigate to page "http://localhost:2368/ghost/#/members"

  And: I wait for 3 seconds



### Escenario: 12- Editar un miembro
  Given: I navigate to page "http://localhost:2368/ghost/#/signin"

  And: I wait for 5 seconds

  When: I log in
  
  And: I wait for 5 seconds

  And: I navigate to page "http://localhost:2368/ghost/#/members"

  And: I wait for 2 seconds

  And: I click a button "Click on the created member" 'h3[class="ma0 pa0 gh-members-list-name "]'

  And: I wait for 2 seconds

  And: I fill with text a field "Fill Member Name" 'input[class="ember-text-field gh-input ember-view"]' "Alice Doe"

  And: I wait for 3 seconds

  And: I fill with text a field "Fill Member Email" 'input[id="member-email"]' "alice@doe.com"

  And: I wait for 3 seconds

  And: I click a button "Click on save btn" 'button[class="gh-btn gh-btn-primary gh-btn-icon ember-view"]'

  And: I wait for 3 seconds

  And: I navigate to page "http://localhost:2368/ghost/#/members"

  And: I wait for 3 seconds




### Escenario: 13- Eliminar un miembro
  Given: I navigate to page "http://localhost:2368/ghost/#/signin"

  And: I wait for 5 seconds

  When: I log in

  And: I wait for 5 seconds

  And: I navigate to page "http://localhost:2368/ghost/#/members"

  And: I wait for 2 seconds
  
  And: I click a button "Click on the new member option" 'h3[class="ma0 pa0 gh-members-list-name "]'

  And: I wait for 2 seconds

  And: I click a button "Click on the settings member option" 'button[class="gh-btn gh-btn-icon icon-only gh-btn-action-icon closed ember-view"]'

  And: I wait for 3 seconds

  And: I click a button "Click on the delete member option" 'button[data-test-button="delete-member"]'

  And: I wait for 3 seconds

  And: I click a button "Click on the delete member option" 'button[data-test-button="confirm"]'

  And: I wait for 3 seconds

  And: I navigate to page "http://localhost:2368/ghost/#/members"

  And: I wait for 3 seconds



### Escenario: 14- Crear una nueva pagina
  Given: I navigate to page "http://localhost:2368/ghost/#/signin"

  And: I wait for 5 seconds

  When: I log in

  And: I wait for 5 seconds

  And: I navigate to page "http://localhost:2368/ghost/#/pages"

  And: I wait for 2 seconds

  And: I click a button "Click on the new page option" 'a[href="#/editor/page/"]'

  And: I wait for 3 seconds

  And: I fill with text a field "Fill Page title" 'textarea[placeholder="Page title"]' "Test Page"

  And: I wait for 3 seconds
  
  And: I fill with text a field "Fill Page content" 'div[data-placeholder="Begin writing your page..."]' "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. "

  And: I wait for 3 seconds

  And: I click a button "Click on publish btn" 'button[class="gh-btn gh-btn-editor darkgrey gh-publish-trigger"]'

  And: I wait for 3 seconds

  And: I click a button "Click on confirm btn" 'button[data-test-button="continue"]'

  And: I wait for 3 seconds

  And: I navigate to page "http://localhost:2368/ghost/#/pages"

  And: I wait for 3 seconds



### Escenario: 15- Editar una nueva pagina
  Given: I navigate to page "http://localhost:2368/ghost/#/signin"

  And: I wait for 5 seconds

  When: I log in

  And: I wait for 5 seconds

  And: I navigate to page "http://localhost:2368/ghost/#/pages"

  And: I wait for 2 seconds

  And: I click a button "Click on the created member" 'h3[class="gh-content-entry-title"]'
  
  And: I wait for 2 seconds

  And: I fill with text a field "Fill Page title" 'textarea[placeholder="Page title"]' "Test Page EDITED"

  And: I wait for 3 seconds

  And: I fill with text a field "Fill Page content" 'div[data-placeholder="Begin writing your page..."]' "Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium, totam rem aperiam, eaque ipsa quae ab illo inventore veritatis et quasi architecto beatae vitae dicta sunt explicabo. Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit, sed quia consequuntur magni dolores eos qui ratione voluptatem sequi nesciunt. Neque porro quisquam est, qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur? Quis autem vel eum iure reprehenderit qui in ea voluptate velit esse quam nihil molestiae consequatur, vel illum qui dolorem eum fugiat quo voluptas nulla pariatur?"

  And: I wait for 3 seconds

  And: I click a button "Click on publish btn" 'button[class="gh-btn gh-btn-editor darkgrey gh-publish-trigger"]'

  And: I wait for 3 seconds

  And: I click a button "Click on confirm btn" 'button[data-test-button="continue"]'

  And: I wait for 3 seconds

  And: I navigate to page "http://localhost:2368/ghost/#/pages"

  And: I wait for 3 seconds



### Escenario: 16- Eliminar una pagina creada 
  Given: I navigate to page "http://localhost:2368/ghost/#/signin"

  And: I wait for 5 seconds

  When: I log in

  And: I wait for 5 seconds

  And: I navigate to page "http://localhost:2368/ghost/#/pages"

  And: I wait for 2 seconds

  And: I click a button "Click on the created page" 'h3[class="gh-content-entry-title"]'

  And: I wait for 2 seconds

  And: I click a button "Click on the Settings button" 'button[title="Settings"]'

  And: I wait for 3 seconds

  And: I click a button "Click on the delete button" 'button[class="gh-btn gh-btn-outline gh-btn-icon gh-btn-fullwidth"]'

  And: I wait for 3 seconds

  And: I click a button "Click on the delete confirm button" 'button[class="gh-btn gh-btn-red gh-btn-icon ember-view"]'

  And: I wait for 3 seconds

  And: I navigate to page "http://localhost:2368/ghost/#/pages"

  And: I wait for 3 seconds



### Escenario: 17- Editar un titulo y descripción del sitio
  Given: I navigate to page "http://localhost:2368/ghost/#/signin"

  And: I wait for 5 seconds

  When: I log in

  And: I wait for 5 seconds

  And: I navigate to page "http://localhost:2368/ghost/#/settings"

  And: I wait for 2 seconds

  And: I click a button "Click on the General page" 'a[href="#/settings/general/"]'

  And: I wait for 2 seconds

  And: I click a button "Click on the expand button" 'button[data-test-toggle-pub-info]'

  And: I wait for 2 seconds

  And: I fill with text a field "Edit Site title" 'input[data-test-title-input]' "Test Site Name EDITED"
  
  And: I wait for 2 seconds

  And: I fill with text a field "Edit Site description" 'input[data-test-description-input]' "Testing 1, 2, 3, Done"

  And: I wait for 2 seconds

  And: I click a button "Click on the Save button" 'button[data-test-button="save"]'

  And: I wait for 2 seconds

  And: I navigate to page "http://localhost:2368/ghost/#/settings"

  And: I wait for 2 seconds

  And: I click a button "Click on the General page" 'a[href="#/settings/general/"]'

  And: I wait for 2 seconds



### Escenario: 18- Editar la zona horaria de la pagina
  Given: I navigate to page "http://localhost:2368/ghost/#/signin"

  And: I wait for 5 seconds

  When: I log in

  And: I wait for 5 seconds

  And: I navigate to page "http://localhost:2368/ghost/#/settings"

  And: I wait for 2 seconds

  And: I click a button "Click on the General page" 'a[href="#/settings/general/"]'

  And: I wait for 2 seconds

  And: I click a button "Click on the expand button" 'button[data-test-toggle-timezone]'

  And: I wait for 2 seconds

  And: I click a button "Click on the expand timezone menu" 'select[name="general[timezone]"]'

  And: I wait for 2 seconds

  And: I click a button "Click on the timezone" 'option[value="America/Bogota"]'

  And: I wait for 2 seconds

  And: I click a button "Click on the Save button" 'button[data-test-button="save"]'

  And: I wait for 2 seconds

  And: I navigate to page "http://localhost:2368/ghost/#/settings"

  And: I wait for 2 seconds

  And: I click a button "Click on the General page" 'a[href="#/settings/general/"]'

  And: I wait for 2 seconds



### Escenario: 19- Editar el idioma de las publicaciones de la página.
  Given: I navigate to page "http://localhost:2368/ghost/#/signin"

  And: I wait for 5 seconds

  When: I log in

  And: I wait for 5 seconds

  And: I navigate to page "http://localhost:2368/ghost/#/settings"

  And: I wait for 2 seconds

  And: I click a button "Click on the General page" 'a[href="#/settings/general/"]'

  And: I wait for 2 seconds

  And: I click a button "Click on the expand button" 'button[data-test-toggle-lang]'

  And: I wait for 2 seconds

  And: I fill with text a field "Edit Site title" 'input[data-test-input="locale"]' "es-test"

  And: I wait for 2 seconds

  And: I click a button "Click on the Save button" 'button[data-test-button="save"]'

  And: I wait for 2 seconds

  And: I navigate to page "http://localhost:2368/ghost/#/settings"

  And: I wait for 2 seconds

  And: I click a button "Click on the General page" 'a[href="#/settings/general/"]'

  And: I wait for 2 seconds



### Escenario: 20- Activar o desactivar el modo oscuro.
  Given: I navigate to page "http://localhost:2368/ghost/#/signin"

  And: I wait for 5 seconds

  When: I log in

  And: I wait for 5 seconds

  And: I click a button "Click on the General page" 'div[class="nightshift-toggle-container"]'

  And: I wait for 3 seconds


  And: I click a button "Click on the General page" 'div[class="nightshift-toggle-container"]'

  And: I wait for 3 seconds