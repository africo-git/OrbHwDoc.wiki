# Control de versiones
Un documento tiene un ciclo de vida durante durante el cual sirve a un propósito.
Los documentos pueden evolucionar durante su ciclo de vida. Para controlar esta evolución se guardan diferentes versiones del documento. 
## Funcionamiento
Sólo se podrán generar versiones consecutivas, tanto a nivel de edición como de revisión.

El control de versiones se basará en propiedades personalizadas del documento.

Cada versión del documento se guardará en sus propias propiedades. Además existirán propiedades para la última versión del documento, la versión actual.

### Propiedades de cada versión
Las propiedades propias de cada revisión sólo se utilizarán para mantener el historial de versiones.

Las propiedades propias de una versión serán:
* orbIssueMajor_[orbIssueNum]: corresponde con la edición
* orbIssueMinor_[orbIssueNum]: corresponde con la revisión
* orbIssueDate_[orbIssueNum] Fecha de generación de la versión
* orbIssueReason[orbIssueNum]: motivo del cambio

_orbIssueNum_ es un una propiedad general del documento que se inicializa a cero durante la creación del mismo. Es de tipo numérico.

### Propiedades de la versión actual
Una de las diferencias de la versión actual respecto de las versiones anteriores, es la existencia de una propiedad _versión_ que junta las propiedades _edición_ y _revisión_.

Las propiedades de la revisión actual serán las que se muestren en los pies de página del documento.

Las propiedades de la versión actual serán:
* orbIssue: concatena las propiedaes orbMajorVer y orbMinorVer, con este formato (1.0)
* orbIssueDate: recoge la fecha de la versión actual
