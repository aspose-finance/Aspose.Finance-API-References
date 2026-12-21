---
title: "Document"
second_title: "Referencia de la API de Aspose.Finance para .NET"
description: "El Document representa todo el documento xbrl en línea. Conceptualmente es la raíz del árbol del documento y proporciona el acceso principal a los datos del documento."
type: docs
weight: 6690
url: /es/net/aspose.finance.xbrl.dom/document/
---
## Document class

El Document representa todo el documento xbrl en línea. Conceptualmente, es la raíz del árbol del documento y proporciona el acceso principal a los datos del documento.

```csharp
public class Document : Node
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [Document](document)() | El constructor predeterminado. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Obtiene el URI base absoluto de este nodo o null si la implementación no pudo obtener un URI absoluto. |
| [CharacterSet](../../aspose.finance.xbrl.dom/document/characterset) { get; } | Obtiene la codificación del documento. |
| [ChildElements](../../aspose.finance.xbrl.dom/document/childelements) { get; } | Obtiene los elementos hijos. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Obtiene los nodos hijos. |
| [ContentType](../../aspose.finance.xbrl.dom/document/contenttype) { get; } | Obtiene el tipo de contenido del documento. |
| [DocumentElement](../../aspose.finance.xbrl.dom/document/documentelement) { get; } | Este es un atributo de conveniencia que permite el acceso directo al nodo hijo que es el elemento del documento. |
| [DocumentURI](../../aspose.finance.xbrl.dom/document/documenturi) { get; } | Obtiene el URI del documento. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Obtiene el primer hijo de este nodo. Si no existe tal nodo, devuelve null. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Obtiene si este nodo tiene hijos. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Obtiene el último hijo de este nodo. Si no existe tal nodo, devuelve null. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Obtiene la parte local del nombre calificado de este nodo. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Obtiene el URI del espacio de nombres de este nodo. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Obtiene el nodo que sigue inmediatamente a este nodo. Si no existe tal nodo, devuelve null. |
| override [NodeName](../../aspose.finance.xbrl.dom/document/nodename) { get; } | Obtiene el nombre del nodo del documento. |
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

### Ver también

* class [Node](../node)
* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- NO EDITAR: generado por xmldocmd para Aspose.Finance.dll -->
