[Apresentação](Presentation)

# Instalação

Este plugin deve ser instalado em "report/unasus", juntamente com os
plugins dependentes:

* ["local/relationship"](https://github.com/UFSC/moodle-local-relationship)
* ["local/tutores"](https://github.com/UFSC/moodle-local-tutores) 

### Instalação Opcional

* ["enrol/relationship"](https://github.com/UFSC/moodle-enrol-relationship.git)
* ["local/report_config"](https://github.com/UFSC/moodle-local-report_config.git)


Permissões
----------

Para que os relatórios possam ser visualizados corretamente as seguintes permissões 
devem ser definidas para os papéis:

|   Capability              | Papel | Descrição |
| --- | --- | --- |
| **report/unasus:view_all** | Coordenadores (tutoria, orientação, curso, avea) | Visualizar relatórios de todos estudantes |
| **report/unasus:view_tutoria** | Tutores | Visualizar relatórios dos estudantes do seu grupo de tutoria |
| **report/unasus:view_orientacao** | Orientadores | Visualizar relatórios dos estudantes do seu grupo de orientação |

Configuração
------------

Para a perfeita apresentação dos relatórios as seguintes configurações apresentadas a 
seguir devem ser verificadas nas atividades dos cursos onde serão instalados os relatórios 
gerencias da UnA-SUS.

### Configuração das atividades

Somente atividades monitoradas com nota definida serão apresentadas nos relatórios UnA-SUS. 

Atividades sem nota serão suprimidas.

Além disso, devem também possuir a data em que se espera concluir a atividade, para que os 
relatórios de prazo possam ser considerados dentro ou fora do prazo de entrega nos relatórios.
Para isso a opção de configuração da atividade “Conclusão da atividade no curso” deve ser 
informada.

Para maiores detalhes veja: [Configuração do curso](Course-setup#atividades)

### Livro de notas

As notas apresentadas em todos os relatórios do plugin seguirão conforme a definição do 
Livro de Notas. Isso inclui a forma em que a nota é apresentada, isto é, seu peso, sua 
escala entre outras definições que podem ser realizadas no livro de notas.

As notas apresentadas em todos os relatórios do plugin serão as definidas nas atividades 
e não no livro de notas , isto é, caso uma nota seja sobreposta no livro de notas ela não
 será utilizada nos relatórios, mas sim a nota dada pelo tutor, ou pelo sistema no caso 
 de avaliação automática, na própria atividade.  

### Plugin de relacionamento (local/relationship)

Relacionamentos devem ser criados para os relatório poderem relacionar tanto os tutores 
quanto os orientadores a seus estudantes.

Os relacionamentos devem ser criados na categoria de curso. Caso um curso tenha várias 
turmas ou edições, uma categoria deve ser criada para a identificação de cada turma/edição, 
e nesta categoria é que os relacionamentos devem ser criados, para que possam englobar 
todos os módulos de cada turma/edição e identificar corretamente os relacionamentos desta 
turma/edição, se houver esta distinção.  

Para que haja a correta identificação de cada tipo de relacionamento, isto é, de tutores 
e de orientadores, uma etiqueta ("tag" do Moodle) deve identificar cada qual, conforme a 
tabela abaixo:

| Tipo de Relacionamento | TAG de identificação|
| --- | --- |
| Tutoria | grupo_tutoria |
| Orientação | grupo_orientacao |

### Plugin report-config

Este plugin auxilia em permitir apresentar ou ocultar as atividades de um curso Moodle. 
 
Uma lista com todas as atividades de todos os módulos do curso Moodle serão apresentadas, 
para que possam ser selecionadas. 

As atividades selecionadas serão apesentadas nos relatórios do plugin de relatórios, 
enquanto as atividades não selecionadas serão desconsideradas durante a montagem, 
isto é, ficarão ocultas. 

### Plugin enrol-relationship

Este plugin auxilia na realização de diversas tarefas automatizadas na inscrição dos 
estudantes, tutores e orientadores nos cursos Moodle onde este método de inscrição 
estiver habilitado.
 
Assim que um novo membro do relacionamento for inserido, ele será inscrito no curso.
 
Se um membro for removido do relacionamento, este membro será desinscrito do curso. 
