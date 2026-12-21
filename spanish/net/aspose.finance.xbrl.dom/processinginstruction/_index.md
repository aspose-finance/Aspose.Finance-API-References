---
title: "ProcessingInstruction"
second_title: "Referencia de la API de Aspose.Finance para .NET"
description: "La clase representa una instrucción de procesamiento utilizada en XML como una forma de mantener información específica del procesador en el texto del documento."
type: docs
weight: 7480
url: /es/net/aspose.finance.xbrl.dom/processinginstruction/
---
## ProcessingInstruction class

La clase representa una "instrucción de procesamiento", usada en XML como una forma de mantener información específica del procesador en el texto del documento.

```csharp
public class ProcessingInstruction : CharacterData
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Obtiene el URI base absoluto de este nodo o null si la implementación no pudo obtener un URI absoluto. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Obtiene los nodos hijos. |
| [Data](../../aspose.finance.xbrl.dom/characterdata/data) { get; set; } | Obtiene o establece los datos de carácter del nodo que implementa esta interfaz. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Obtiene el primer hijo de este nodo. Si no existe tal nodo, devuelve null. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Obtiene si este nodo tiene hijos. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Obtiene el último hijo de este nodo. Si no existe tal nodo, devuelve null. |
| [Length](../../aspose.finance.xbrl.dom/characterdata/length) { get; } | Obtiene el número de unidades de 16 bits disponibles a través de los datos. Esto puede tener el valor cero, es decir, los nodos CharacterData pueden estar vacíos. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Obtiene la parte local del nombre calificado de este nodo. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Obtiene el URI del espacio de nombres de este nodo. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Obtiene el nodo que sigue inmediatamente a este nodo. Si no existe tal nodo, devuelve null. |
| override [NodeName](../../aspose.finance.xbrl.dom/processinginstruction/nodename) { get; } | Obtiene el nombre de esta instrucción de procesamiento. |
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
| virtual [AppendData](../../aspose.finance.xbrl.dom/characterdata/appenddata)(string) | Añade la cadena al final de los datos de caracteres del nodo. |
| virtual [DeleteData](../../aspose.finance.xbrl.dom/characterdata/deletedata)(int, int) | Elimina un rango de contenido del nodo. |
| virtual [InsertData](../../aspose.finance.xbrl.dom/characterdata/insertdata)(int, string) | Inserta una cadena en la posición especificada. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Elimina el nodo hijo indicado por old child de la lista de hijos. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Reemplaza el nodo hijo old child con new child en la lista de hijos, y devuelve el nodo hijo old child. |
| virtual [ReplaceData](../../aspose.finance.xbrl.dom/characterdata/replacedata)(int, int, string) | Reemplaza los caracteres que comienzan en la posición especificada con la cadena especificada. |
| virtual [Substring](../../aspose.finance.xbrl.dom/characterdata/substring)(int, int) | Extrae un rango de datos del nodo. |

### Ver también

* class [CharacterData](../characterdata)
* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- NO EDITAR: generado por xmldocmd para Aspose.Finance.dll -->
