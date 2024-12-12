# FAQ - Frequently Asked Questions ❓

## English Version 🇬🇧

Here are some of the most common questions about PlanMilT, particularly focused on installation and configuration.

---

### General Questions 🌍

**Q: What is PlanMilT?**  
A: PlanMilT is a tactical military planning tool designed to assist in creating, editing, and managing geospatial plans for operations.  

**Q: Where can I test the application?**  
A: You can test the application at [aescoladatatica.fun](http://aescoladatatica.fun/PlanMilT/) or the GitHub Pages demo: [jonny-marcos.github.io/PlanMilT](https://jonny-marcos.github.io/PlanMilT).

---

### Installation Problems 🛠️

**Q: XAMPP is installed, but the browser says “File Not Found.” What should I do?**  
A: Ensure you placed the PlanMilT files in the `htdocs` folder inside your XAMPP directory. The correct path should look like this:
C:\xampp\htdocs\PlanMilT\
Then, access the application at `http://localhost/PlanMilT`.

**Q: I see a “403 Forbidden” error when accessing the application.**  
A: This error usually occurs due to file or folder permissions. Ensure that the folder containing the application is not restricted. On Windows:
- Right-click the `PlanMilT` folder → Properties → Security → Ensure “Everyone” has read access.

**Q: PHP files are not running; the browser displays the code instead.**  
A: This happens when PHP is not enabled on your server. Ensure the following:
- Apache is running in the XAMPP Control Panel.
- PHP is installed and correctly configured.

**Q: SQLite database errors appear when running the application.**  
A: Ensure the `bd.db` file is in the correct directory (`database` folder). Additionally:
- Verify read and write permissions for the database file. On Linux:
  ```bash
  sudo chmod 755 database/bd.db
  sudo chown www-data:www-data database/bd.db
  ```

**Q: How do I fix “Missing Extensions” errors in PHP?**  
A: Some PHP extensions, such as `pdo_sqlite`, must be enabled. To enable them:
- Open the `php.ini` file (found in your PHP installation directory).
- Uncomment the required extensions by removing the `;` at the beginning of lines, such as:
  ```
  extension=pdo_sqlite
  ```
- Restart your web server.

---

### Performance and Compatibility ⚙️

**Q: The application is slow or crashes when importing large KMZ files.**  
A: PlanMilT processes KMZ files in memory, which can be resource-intensive. For better performance:
- Reduce the size of your KMZ files.
- Ensure your server has sufficient memory and processing power.

**Q: Can I use PlanMilT without an internet connection?**  
A: Yes, PlanMilT is designed to work offline. Make sure all necessary files (like `bd.db` and icons) are stored locally.

**Q: Which browsers are supported?**  
A: PlanMilT works best on modern browsers like Google Chrome, Mozilla Firefox, and Microsoft Edge. Avoid using Internet Explorer.

---

## Versão em Português 🇧🇷

Aqui estão algumas das perguntas mais comuns sobre o PlanMilT, especialmente relacionadas à instalação e configuração.

---

### Perguntas Gerais 🌍

**P: O que é o PlanMilT?**  
R: O PlanMilT é uma ferramenta de planejamento militar tático projetada para auxiliar na criação, edição e gerenciamento de planos geoespaciais para operações.  

**P: Onde posso testar a aplicação?**  
R: Você pode testar a aplicação em [aescoladatatica.fun](http://aescoladatatica.fun/PlanMilT/) ou na demonstração no GitHub Pages: [jonny-marcos.github.io/PlanMilT](https://jonny-marcos.github.io/PlanMilT).

---

### Problemas de Instalação 🛠️

**P: O XAMPP está instalado, mas o navegador exibe “File Not Found”. O que fazer?**  
R: Certifique-se de que os arquivos do PlanMilT estão na pasta `htdocs` dentro do diretório do XAMPP. O caminho correto deve ser:
C:\xampp\htdocs\PlanMilT\
Em seguida, acesse a aplicação em `http://localhost/PlanMilT`.

**P: Aparece um erro “403 Forbidden” ao acessar a aplicação.**  
R: Este erro geralmente ocorre devido às permissões de arquivos ou pastas. Certifique-se de que a pasta da aplicação não está restrita. No Windows:
- Clique com o botão direito na pasta `PlanMilT` → Propriedades → Segurança → Certifique-se de que “Todos” têm permissão de leitura.

**P: Os arquivos PHP não estão sendo executados; o navegador exibe o código em vez disso.**  
R: Isso ocorre quando o PHP não está ativado no servidor. Verifique o seguinte:
- O Apache está em execução no Painel de Controle do XAMPP.
- O PHP está instalado e configurado corretamente.

**P: Aparecem erros no banco de dados SQLite ao executar a aplicação.**  
R: Certifique-se de que o arquivo `bd.db` está no diretório correto (pasta `database`). Além disso:
- Verifique as permissões de leitura e escrita para o arquivo do banco de dados. No Linux:
  ```bash
  sudo chmod 755 database/bd.db
  sudo chown www-data:www-data database/bd.db
  ```

**P: Como corrigir erros de “Extensões Ausentes” no PHP?**  
R: Algumas extensões PHP, como `pdo_sqlite`, precisam ser ativadas. Para ativá-las:
- Abra o arquivo `php.ini` (encontrado no diretório de instalação do PHP).
- Descomente as extensões necessárias removendo o `;` no início das linhas, como:
  ```
  extension=pdo_sqlite
  ```
- Reinicie o servidor web.

---

### Desempenho e Compatibilidade ⚙️

**P: A aplicação está lenta ou trava ao importar arquivos KMZ grandes.**  
R: O PlanMilT processa os arquivos KMZ na memória, o que pode exigir muitos recursos. Para melhorar o desempenho:
- Reduza o tamanho dos seus arquivos KMZ.
- Certifique-se de que o servidor possui memória e capacidade de processamento suficientes.

**P: Posso usar o PlanMilT sem conexão com a internet?**  
R: Sim, o PlanMilT foi projetado para funcionar offline. Certifique-se de que todos os arquivos necessários (como `bd.db` e ícones) estão armazenados localmente.

**P: Quais navegadores são compatíveis?**  
R: O PlanMilT funciona melhor em navegadores modernos como Google Chrome, Mozilla Firefox e Microsoft Edge. Evite usar o Internet Explorer.

