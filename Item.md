# Descrição breve:
Esta interface serve para definir os atributos de cada item que vai aparecer na árvore de resultados.

# Descrição detalhada:

Esta interface serve para definir os atributos de cada item que vai aparecer no output, isto é, na árvore de resultados.

É deveras importante implementar esta interface para definir o nome do respectivo item, bem como o texto que deve de aparecer quando se seleciona o item (text_Preview) e a palavra/frase que aparece a sublinhado (text_Highlighted) nesse texto. 

public void setItem(String name_item, String text_Preview, String text_Highlighted);

De salientar que no ponto de extensão OutputPreview (ver wiki), quando o cliente faz double-clicking num item da árvore de resultados (output), é lhe retornado o Item correspondente, com os atributos que foram definidos por quem implementou. É devolvido o Item para quem implementa, poder decidir o que fazer com o Item.

ex: se no método SpecialData for definido o file do Item, quando se fizer double-click, pode-se abrir o file:

```java
        @Override
	public void doubleClick(Item e) {
		
		editor_search.openFile((File) e.getSpecialData());
		
	}