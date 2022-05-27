Qualquer mudança feita no banco de dados está documentada dentro de `/scr/database/migrations`

#### Executar a rotina de migração
- Basta executar o comando `npx sequelize-cli db:migrate`

#### Criar uma rotina de migração
- Execute o comando `npx sequelize-cli migration:generate --name nomeDaSuaRotinaDeMigração`
- Você encontrará um arquivo `.js` em `/scr/database/migrations` com uma timestamp e o nome da sua rotina de migração
- Consulte a [documentação](https://sequelize.org/docs/v6/other-topics/migrations/) oficial do sequelize para saber quais comando podem ser utilizados na rotina. PS: você também pode usar como referências as rotinas de migração que já fizemos ;)
- Informações tiradas do [tutorial](https://victoronwuzor.medium.com/how-to-setup-sequelize-migration-in-a-nestjs-project-b4aec1f88612)