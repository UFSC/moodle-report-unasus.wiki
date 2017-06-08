# Configuração do Curso e Atividades

Somente atividades monitoradas serão apresentadas nos relatórios.  São elas:
                                                                  
* "mod/assign" (Texto Online)
* "mod/data" (Database)
* "mod/forum" (Fórum)
* "mod/lti" (Learning Tool Interoperability - external tool)
* "mod/quiz" (Quiz)
* "mod/scorm" (SCORM activity)

Mesmo as atividades listadas acima precisam ser devidamente configuradas para 
que possam ser apresentadas nos relatórios.
 
A seguir são descritos os passos para a devida configuração do curso e das 
atividades. 

## Curso 

Cada curso que for utilizar o plugin de relatórios deve ser configurado corretamente.

Para isso o acompanhamento de conclusão deve ser habilitado para o curso como um todo, 
conforme a figura abaixo:

![configuracao_curso](https://github.com/UFSC/moodle-report-unasus/wiki/configuracao_curso.png)

### Relacionamentos

Os relacionamentos de tutoria e de orientação devem ser criados na categoria imediatamente superior 
à categoria que agrupa os cursos Moodle.

Para que haja a correta identificação de cada tipo de relacionamento, isto é, de tutores 
e de orientadores, uma etiqueta ("tag" do Moodle) deve identificar cada qual, conforme a 
tabela abaixo:

| Tipo de Relacionamento | TAG de identificação|
| --- | --- |
| Tutoria | grupo_tutoria |
| Orientação | grupo_orientacao |

Para maiores detalhes sobre a configuração dos relacionamentos veja: [Relacionamentos](https://github.com/UFSC/moodle-local-relationship/blob/master/README.md)

### Inscrição

Cada curso Moodle pode ser configurado para o método de inscrição "Relationship  sync" 
instalado pelo plugin "enrol/relationship", no caso do plugin ter sido instalado.

Para cada curso Moodle pode ser inserido o método de incrição para manter sincronizado 
o conjunto de inscritos conforme a definição dos relacionamentos. A figura abaixo 
apresenta como o método de inscrição pode ser inserido, em um curso Moodle:

![configuracao_metodo_inscricao](https://github.com/UFSC/moodle-report-unasus/wiki/configuracao_metodo_inscricao.png)

Para maiores detalhes sobre a configuração do método de inscrição veja: [enrol-relationship](https://github.com/UFSC/moodle-enrol-relationship/wiki)

## Atividades
 
As atividades devem ter duas características para os relatórios:

* Avaliação: com nota definida.
* Conclusão: com acompanhamento de conclusão habilitado, com condições definidas e 
com a data de conclusão habilitada e definida.

Para que os dados de nota apareçam, as atividades definidas na lista acima deverão 
ter a opção “Nota” definida em suas configurações, conforme é apresentado no 
exemplo da abaixo.

![configuracao_atividade_nota](https://github.com/UFSC/moodle-report-unasus/wiki/configuracao_atividade_nota.png)

Além disso, devem também possuir a data em que se espera concluir a atividade, para 
que possa ser considerada dentro ou fora do prazo de entrega nos relatórios. Para 
isso a opção de configuração da atividade “Conclusão da atividade no curso” deve ser 
informada, como é exemplificado na figura abaixo.

![configuracao_atividade_conclusao](https://github.com/UFSC/moodle-report-unasus/wiki/configuracao_atividade_conclusao.png)
 