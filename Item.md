Para uma breve descrição deste Elemento: [Item PT](../wiki/Item#descri%C3%A7%C3%A3o-breve)

For a brief description of this Element: [Item ENG](../wiki/Item#descri%C3%A7%C3%A3o-breve)

# Descrição breve:
Esta interface serve para definir os atributos de cada item que vai aparecer na árvore de resultados.

# Descrição detalhada:

Esta interface serve para definir os atributos de cada item que vai aparecer no output, isto é, na árvore de resultados.

É deveras importante implementar esta interface para definir o nome do respectivo item, bem como o texto que deve de aparecer quando se seleciona o item (text_Preview) e a palavra/frase que aparece a sublinhado (text_Highlighted) nesse texto. 

public void setItem(String name_item, String text_Preview, String text_Highlighted);

De salientar que no ponto de extensão OutputPreview (ver wiki), quando o cliente faz double-clicking num item da árvore de resultados (output), é lhe retornado o Item correspondente, com os atributos que foram definidos por quem implementou. É devolvido o Item para quem implementa, poder decidir o que fazer com o Item.

ex: se no método SpecialData for definido o file do Item, quando se fizer double-click, pode-se abrir o file:

    @Override
	public void doubleClick(Item e) {
		
		editor_search.openFile((File) e.getSpecialData());
		
	}


***

# Brief description:
This interface is used to define the attributes of each item that will be shown in the result tree.

# Detailed Description:

This interface is used to define the attributes of each item that will be shown in the output, that is, in the result tree.

It is very important to implement this interface to define the name of the respective item and the text that should appear when you select the item (text_Preview) and the word / phrase that appears highlighted (text_Highlighted) in this text.

public void setItem (String item_name, text_Preview String, String text_Highlighted);

To point out that in the extension point OutputPreview (see wiki), when the user makes double-clicking an item in the result tree (output), it is returned the corresponding item with the attributes that were defined by who implemented. It is returned the item, so that the person who implements it can decide what to do with the item.

ex: if in the method SpecialData is set the file of the item, when you double click  you can open the file:



    @Override
	public void doubleClick(Item e) {
		
		editor_search.openFile((File) e.getSpecialData());
		
	}