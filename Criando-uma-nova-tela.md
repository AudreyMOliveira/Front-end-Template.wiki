Para criar uma nova tela, devemos:

```html
<ui:composition template="/templates/indexServicos2.xhtml"
	xmlns="http://www.w3.org/1999/xhtml"
	xmlns:f="http://java.sun.com/jsf/core"
	xmlns:h="http://java.sun.com/jsf/html"
	xmlns:ui="http://java.sun.com/jsf/facelets"
	xmlns:c="http://java.sun.com/jsp/jstl/core"
	xmlns:jsf="http://xmlns.jcp.org/jsf">

	<ui:define name="corpo">
		<h:form prependId="false">

			<!--inputHidden aqui -->

			<section class="content-header">
				<!-- título da janela -->
				<h1>
					<!-- output com o título da janela -->
				</h1>

				<!-- Botoes de controle da  tela -->
				<div class="breadcrumb">
					<!-- Botões da tela, salvar cancelar e voltar -->
				</div>
			</section>
			<section class="content">
				<div class="row">
					<div class="col-xs-12">
					<!--Conteudo da página -->			
					</div>
				</div>
			</section>
		</h:form>
	</ui:define>
</ui:composition>

 ```

Neste trecho de código são criados os componentes mínimos da página. O título, os botões que anteriormente faziam parte da div footer, e uma tela em branco. 

- O Titulo da pagina deve estar dentro do h1.
- Colocar os botões da página em torno da div  class="breadcrumb"
-