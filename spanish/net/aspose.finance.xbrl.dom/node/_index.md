---
title: "Node"
second_title: "Referencia de la API de Aspose.Finance para .NET"
description: "La clase Node es el tipo de dato principal para todo el modelo de objetos Document. Representa un único nodo en el árbol del documento."
type: docs
weight: 7460
url: /es/net/aspose.finance.xbrl.dom/node/
---
## Node class

La clase Node es el tipo de dato principal para todo el modelo de objetos Document. Representa un único nodo en el árbol del documento.

```csharp
public abstract class Node
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Obtiene el URI base absoluto de este nodo o null si la implementación no pudo obtener un URI absoluto. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Obtiene los nodos hijos. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Obtiene el primer hijo de este nodo. Si no existe tal nodo, devuelve null. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Obtiene si este nodo tiene hijos. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Obtiene el último hijo de este nodo. Si no existe tal nodo, devuelve null. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Obtiene la parte local del nombre calificado de este nodo. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Obtiene el URI del espacio de nombres de este nodo. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Obtiene el nodo que sigue inmediatamente a este nodo. Si no existe tal nodo, devuelve null. |
| abstract [NodeName](../../aspose.finance.xbrl.dom/node/nodename) { get; } | Obtiene el nombre del nodo, según su tipo. |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | Obtiene el tipo de nodo. |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | Obtiene o establece el valor de este nodo, dependiendo de su tipo. |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | Obtiene el objeto documento asociado a este nodo. |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | Obtiene el nodo padre. |
| virtual [Prefix](../../aspose.finance.xbrl.dom/node/prefix) { get; set; } | Obtiene o establece el prefijo del espacio de nombres de este nodo. |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | Obtiene el nodo que precede inmediatamente a este nodo. Si no existe tal nodo, esto devuelve null. |
| virtual [TextContent](../../aspose.finance.xbrl.dom/node/textcontent) { get; set; } | Obtiene o establece el contenido de texto de este nodo y sus descendientes. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | Añade el nodo newChild al final de la lista de hijos de este nodo. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Elimina el nodo hijo indicado por old child de la lista de hijos. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Reemplaza el nodo hijo old child con new child en la lista de hijos, y devuelve el nodo hijo old child. |

## Campos

| Nombre | Descripción |
| --- | --- |
| const [COMMENT_NODE](../../aspose.finance.xbrl.dom/node/comment_node) | Tipo de nodo de comentario. |
| const [DOCUMENT_NODE](../../aspose.finance.xbrl.dom/node/document_node) | Tipo de nodo de documento. |
| const [DOCUMENT_TYPE_NODE](../../aspose.finance.xbrl.dom/node/document_type_node) | Tipo de nodo de tipo de documento. |
| const [ELEMENT_NODE](../../aspose.finance.xbrl.dom/node/element_node) | Tipo de nodo de elemento. |
| const [PROCESSING_INSTRUCTION_NODE](../../aspose.finance.xbrl.dom/node/processing_instruction_node) | Tipo de nodo de instrucción de procesamiento. |
| const [TEXT_NODE](../../aspose.finance.xbrl.dom/node/text_node) | Tipo de nodo de texto. |

### Ver también

* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- NO EDITAR: generado por xmldocmd para Aspose.Finance.dll -->
