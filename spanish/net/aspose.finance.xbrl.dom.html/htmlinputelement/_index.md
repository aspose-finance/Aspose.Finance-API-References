---
title: "HTMLInputElement"
second_title: "Referencia de la API de Aspose.Finance para .NET"
description: "La clase representa un control de formulario. Dependiendo del entorno en el que se visualice la página, la propiedad value puede ser de solo lectura para el tipo de entrada de carga de archivos. Para el tipo de entrada de contraseña, el valor real devuelto puede estar enmascarado para evitar uso no autorizado. Consulte la definición del elemento INPUT en HTML 4.01."
type: docs
weight: 6980
url: /es/net/aspose.finance.xbrl.dom.html/htmlinputelement/
---
## HTMLInputElement class

La clase representa un control de formulario. Dependiendo del entorno en el que se visualice la página, la propiedad value puede ser de solo lectura para el tipo de entrada de carga de archivos. Para el tipo de entrada "password", el valor real devuelto puede estar enmascarado para evitar un uso no autorizado. Consulte la definición del elemento INPUT en HTML 4.01.

```csharp
public class HTMLInputElement : HTMLElement
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Attributes](../../aspose.finance.xbrl.dom/element/attributes) { get; } | Obtiene los atributos del elemento. |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Obtiene el URI base absoluto de este nodo o null si la implementación no pudo obtener un URI absoluto. |
| [ChildElements](../../aspose.finance.xbrl.dom/element/childelements) { get; } | Obtiene los elementos hijos del elemento. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Obtiene los nodos hijos. |
| [ClassName](../../aspose.finance.xbrl.dom.html/htmlelement/classname) { get; set; } | Obtiene o establece el atributo class del elemento. Este atributo ha sido renombrado debido a conflictos con la palabra clave "class" expuesta por muchos lenguajes. Consulte la definición del atributo class en HTML 4.01. |
| [Dir](../../aspose.finance.xbrl.dom.html/htmlelement/dir) { get; set; } | Obtiene o establece la dirección base del texto neutral en cuanto a dirección y la direccionalidad de las tablas. Consulte la definición del atributo dir en HTML 4.01. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Obtiene el primer hijo de este nodo. Si no existe tal nodo, devuelve null. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Obtiene si este nodo tiene hijos. |
| [Id](../../aspose.finance.xbrl.dom.html/htmlelement/id) { get; set; } | Obtiene o establece el identificador del elemento. Consulte la definición del atributo id en HTML 4.01. |
| [Lang](../../aspose.finance.xbrl.dom.html/htmlelement/lang) { get; set; } | Obtiene o establece el código de idioma definido en RFC 1766. Consulte la definición del atributo lang en HTML 4.01. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Obtiene el último hijo de este nodo. Si no existe tal nodo, devuelve null. |
| override [LocalName](../../aspose.finance.xbrl.dom/element/localname) { get; } | Obtiene el nombre local del elemento. |
| override [NamespaceURI](../../aspose.finance.xbrl.dom/element/namespaceuri) { get; } | Obtiene el URI del espacio de nombres del elemento. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Obtiene el nodo que sigue inmediatamente a este nodo. Si no existe tal nodo, devuelve null. |
| override [NodeName](../../aspose.finance.xbrl.dom/element/nodename) { get; } | Obtiene el nombre del nodo del elemento. |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | Obtiene el tipo de nodo. |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | Obtiene o establece el valor de este nodo, dependiendo de su tipo. |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | Obtiene el objeto documento asociado a este nodo. |
| [ParentElement](../../aspose.finance.xbrl.dom/element/parentelement) { get; } | Obtiene el elemento padre del elemento. |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | Obtiene el nodo padre. |
| override [Prefix](../../aspose.finance.xbrl.dom/element/prefix) { get; } | Obtiene el prefijo del elemento. |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | Obtiene el nodo que precede inmediatamente a este nodo. Si no existe tal nodo, esto devuelve null. |
| override [TextContent](../../aspose.finance.xbrl.dom/element/textcontent) { get; set; } | Obtiene el contenido de texto del elemento. |
| [Title](../../aspose.finance.xbrl.dom.html/htmlelement/title) { get; set; } | Obtiene o establece el título descriptivo del elemento. Consulte la definición del atributo title en HTML 4.01. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | Añade el nodo newChild al final de la lista de hijos de este nodo. |
| [GetAttribute](../../aspose.finance.xbrl.dom/element/getattribute)(string) | Obtiene el valor de un atributo por nombre. |
| [GetAttributeNS](../../aspose.finance.xbrl.dom/element/getattributens)(string, string) | Obtiene el valor de un atributo por nombre local y URI del espacio de nombres. |
| [HasAttribute](../../aspose.finance.xbrl.dom/element/hasattribute)(string) | Devuelve true cuando un atributo con un nombre dado está especificado en este elemento o tiene un valor predeterminado, false en caso contrario. |
| [HasAttributeNS](../../aspose.finance.xbrl.dom/element/hasattributens)(string, string) | Devuelve true cuando un atributo con un nombre local y URI del espacio de nombres dados está especificado en este elemento o tiene un valor predeterminado, false en caso contrario. |
| [RemoveAttribute](../../aspose.finance.xbrl.dom/element/removeattribute)(string) | Elimina un atributo por nombre. |
| [RemoveAttributeNS](../../aspose.finance.xbrl.dom/element/removeattributens)(string, string) | Elimina un atributo por nombre local y URI del espacio de nombres. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Elimina el nodo hijo indicado por old child de la lista de hijos. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Reemplaza el nodo hijo old child con new child en la lista de hijos, y devuelve el nodo hijo old child. |
| [SetAttribute](../../aspose.finance.xbrl.dom/element/setattribute)(string, string) | Añade un nuevo atributo. Si un atributo con ese nombre ya está presente en el elemento, su valor se cambia para que sea el del parámetro value. |
| [SetAttributeNS](../../aspose.finance.xbrl.dom/element/setattributens)(string, string, string) | Añade un nuevo atributo. Si un atributo con el mismo nombre local y URI del espacio de nombres ya está presente en el elemento, su prefijo se cambia para que sea la parte de prefijo de qualifiedName, y su valor se cambia para que sea el parámetro value. |

### Ver también

* class [HTMLElement](../htmlelement)
* namespace [Aspose.Finance.Xbrl.Dom.Html](../../aspose.finance.xbrl.dom.html)
* assembly [Aspose.Finance](../../)

<!-- NO EDITAR: generado por xmldocmd para Aspose.Finance.dll -->
