# ABAS.JS #

O abas.js é um facilitador para criação de novas abas, por definição para se criar as abas no template, é necessário criar seguinte estrutura: 

### **Estrutura Original:**

```HTML  <div class="col-md-6">
              <!-- navbar -->
              <div class="nav-tabs-custom">
              <!-- Listagem de link de abas -->
                <ul class="nav nav-tabs pull-right">
                  <li><a href="#tab_1-1">Tab 1</a></li>
                  <li><a href="#tab_2-2">Tab 2</a></li>
                  <li><a href="#tab_3-2">Tab 3</a></li>
                </ul> 
                <div class="tab-content">
                  <div class="tab-pane active" id="tab_1-1">
    	             <!-- Conteudo da aba aqui -->
                  </div>
                  <div class="tab-pane" id="tab_1-2"> 
                    <!-- Conteudo da aba aqui -->
                  </div>
                  <div class="tab-pane" id="tab_1-3"> 
                    <!-- Conteudo da aba aqui -->
                  </div> 
                </div>
              </div>
           </div>
```


Para sintetizar o código, foi criado o seguinte jQuery:

```javascript

jQuery( document ).ready(function() {

/*Seleciona todas as abas criadas pane= array de objetos .tab-pane*/
var pane = $(".tab-pane");
var legenda = [];
jQuery(pane.children("h3")).css("display","none");
/*Cria a "tab-content"*/
jQuery(pane).wrapAll("<div class='tab-content'></div>");

/*Cria a nav-tabs-custom fora de todas as tab-content (O normal é existir apenas uma).*/ 
jQuery(".tab-content").wrapAll("<div class='nav-tabs-custom'></div>");

/*Cria a ul dentro da Nav*/
jQuery(".nav-tabs-custom").prepend("<ul class='nav nav-tabs'></ul>");

/*Para criar a lista de LI*/
Object.keys(pane);
Object.keys(legenda);

/*loop para array de abas*/

for (var i=0; i < pane.length; i++){ 
	
var	meio = pane[i].id;
/*titulo da aba*/

legenda =  pane.children("h3");
	legenda = legenda[i].innerHTML;
	
	jQuery(".nav-tabs").append("<li><a data-toggle='tab' href=#" + meio + ">"+ legenda +"</a></li>");

	 console.log(pane[i].id);
	 
 }
/*Ativa a primeira aba*/
 jQuery(".nav-tabs > li:nth-child(1)").addClass("active");
 jQuery(" .tab-content > div:nth-child(1)").addClass("active");

 
/*FIM DAS ABAS*/
```

Portanto, para se criar as abas numa nova tela, basta usar a classe .tab-pane e criar um id.

```HTML 
  <div class="tab-pane" id="ID_da_aba">`
     <h3>Nome da Aba</h3>
```

### Dicas:
* Utilize a tag h3 para dar título a aba. 
* O Id é obrigatório.

### Links Uteis
* https://jqueryui.com/tabs/
* http://getbootstrap.com/2.3.2/javascript.html#tabs




