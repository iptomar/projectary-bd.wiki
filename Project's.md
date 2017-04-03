# Project a razão de todo este projecto existir
# Project

O **project** é o projecto propriamente dito. Claro que este está associado a uma **application** que consiste numa candidatura a projecto.

# ProjectLog

Esta tabela serve como conector para cada acta feita para um determinado projecto. Esta acta é referente a um **project**. E tem uma descrição **desc**. Mas os anexos propriamente ditos dessas mesma acta estão guardados em **projectlogdoc**.

# ProjectLogDoc

Para uma tabela **projectlog** podem existir diversas tabelas **projectlogdoc**. Cada um destas tabelas **projectlogdoc** contem um anexo especifico relativo a uma acta, aqui podes encontrar: digitalizações de actas de reunião, ou digitalizações de sumários anexos a uma reunião, por exemplo.

# ProjectGroup

Esta tabela relaciona um grupo de pessoas com um projecto. Sempre que um projecto é criado este tem que estar associado a um grupo de pessoas **groupentity** que por sua vez vai estar associado a um projecto.

### Por vezes vários grupos podem estar a trabalhar no mesmo projecto

Sim pode acontecer por vezes diversos grupos (**groupentity**) podem estar a trabalhar no mesmo projecto. Por isso tens a tabela **projectgroup** que te permite relacionar diversos grupos **groupentity** com um só projecto **project** através do **projectgroup**.

# ProjectWeb

Esta tabela tem uma e uma só função defenir se um projecto está ou não visivél na web. Caso seja criada uma tabela **projectweb** para um determinado projecto **project**, significa então que se projecto vai ser disponibilizado na internet.
