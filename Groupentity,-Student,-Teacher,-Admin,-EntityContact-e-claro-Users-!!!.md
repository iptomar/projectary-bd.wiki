# Ok todos os projectos com utilizadores tem papeis certo?

Aqui os teus papeis sao desempenhados como estudante, docente e docente responsável conhecido como admin (no caso de ser visitante a variável active é colocada a false). Esses mesmos papeis são representados com auxilio as tabelas **student**, **teacher** e **admin**. O teu utilizador pode assim desempenhar vários papeis conforme a situação o user estará relacionado com uma entidade diferente.

## Student, Teacher e Admin
### A tua forma de categorizar os teus users

Estas classes servem exclusivamente para esclarecer os **papeis** desempenhados pelos teus **users**.

## GroupEntity
### O que acontece quando juntas um ou mais alunos, um docente (orientador) e um docente responsável

Este é exactamente o funcionamento normal de um projecto precisas exactamente destas pessoas para constituir o grupo de pessoas para forma um grupo para projecto. Essas pessoas reúnem-se aqui na tua tabela **groupentity**.

### Esta pessoas não se juntam para ficarem a olhar umas para as outras

É claro que este projecto esta associado a uma candidatura de projecto **applicationgroup** que pode ser ou não aprovada por um Docente Responsável **approvedby** e a respectiva data em que isso aconteceu **approvedin**.

## EntityContact
### Ok esta é facil de entender para guardares os contactos das pessoas envolvidas conta com isto

O contacto pode ser qualquer coisa: mail, número de telefone, etc.




