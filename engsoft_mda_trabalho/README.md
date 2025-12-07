README - Pacote MDA exemplo
==========================

Conteúdo:
- Documento.md  -> Documento principal com introdução, descrição, análise.
- models/*.puml  -> Arquivos PlantUML para CIM, PIM e PSM.
- src/...       -> Código Java de exemplo (modelo PSM).
- mapping.md    -> Resumo de como os elementos do modelo mapeiam para o código.

Como gerar imagens dos diagramas:
1. Baixe PlantUML (plantuml.jar) e Graphviz.
2. Execute: java -jar plantuml.jar models/CIM.puml
   Isso gera CIM.png no mesmo diretório.

Como gerar código a partir de UML (opções):
- StarUML: abra os .puml ou modele no StarUML e use plugin Java Code Generation.
- Eclipse + Papyrus + Acceleo: transformar modelos EMF/UML em Java.
- Modelio: oferece geração de código Java a partir de modelos UML.

