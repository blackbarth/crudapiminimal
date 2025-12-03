# Construindo sua Primeira API CRUD Completa com C# e .NET 8

Bem-vindo, desenvolvedor em ascensão! Este tutorial é o primeiro passo no que chamaremos de sua "Jornada do Herói" no desenvolvimento de back-end. Juntos, vamos construir um projeto completo do zero—um projeto que você pode codificar do início ao fim.

Nosso objetivo principal é construir uma API CRUD (Create, Read, Update, Delete) totalmente funcional para gerenciar uma lista de registros de "Pessoa". Esta é uma habilidade fundamental para qualquer desenvolvedor de back-end, e ao final, você terá um projeto tangível que demonstra sua capacidade de trabalhar com tecnologias web essenciais.

Usaremos as seguintes tecnologias principais para dar vida ao nosso projeto:

- **.NET 8**: A versão mais recente da poderosa e moderna plataforma de desenvolvimento da Microsoft.
- **Minimal APIs**: Uma maneira simplificada de construir APIs rápidas e leves em .NET sem o excesso de código das controladores tradicionais.
- **Entity Framework Core**: Um Mapeador Objeto-Relacional (ORM) que nos permite trabalhar com um banco de dados usando objetos C#.
- **SQLite**: Um banco de dados simples, baseado em arquivo, perfeito para aprendizado e desenvolvimento.
- **Swagger**: Uma interface interativa para testar e explorar nossos endpoints de API diretamente do navegador.

Vamos pegar nosso café (ou água) e começar criando nosso espaço de trabalho digital.

------

## 1. Configurando seu Espaço de Trabalho Digital

Antes de escrevermos qualquer código C#, precisamos criar a estrutura do projeto. Usaremos a interface de linha de comando (CLI) do .NET para configurar tudo rapidamente.

### 1.1. Criando o Projeto

Siga estas etapas em seu terminal ou prompt de comando para inicializar o projeto.

1. Verifique sua versão do .NET. Este tutorial usa .NET 8, mas é sempre uma boa prática verificar quais SDKs você tem instalados.
2. Crie uma nova pasta de projeto. Este comando criará um novo diretório chamado Person e o navegará para dentro dele, nos dando um espaço limpo para nosso projeto.
3. Crie um novo projeto de Web API. Este comando cria um novo projeto dentro de nossa pasta Person e usa a flag `--minimal` para configurá-lo para Minimal APIs.

A flag `--minimal` é significativa porque diz ao .NET para configurar nosso projeto sem controladores tradicionais. Em vez disso, todos os nossos endpoints de API serão definidos diretamente e de forma concisa em nosso código, tornando uma ótima maneira de aprender os fundamentos de como as APIs funcionam.

### 1.2. Uma Primeira Olhada em Minimal APIs

O modelo de projeto padrão inclui um endpoint de exemplo de previsão do tempo para você começar. Nossa primeira tarefa é limpar isso para que tenhamos um canvas em branco. Abra seu projeto no seu editor de código preferido e navegue até o arquivo Program.cs.

Aqui está a visualização "antes" do Program.cs com o código de exemplo:

```csharp
var builder = WebApplication.CreateBuilder(args);

// Add services to the container.
// Learn more about configuring Swagger/OpenAPI at https://aka.ms/aspnetcore/swashbuckle
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

// Configure the HTTP request pipeline.
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();

var summaries = new[]
{
    "Freezing", "Bracing", "Chilly", "Cool", "Mild", "Warm", "Balmy", "Hot", "Sweltering", "Scorching"
};

app.MapGet("/weatherforecast", () =>
{
    var forecast =  Enumerable.Range(1, 5).Select(index =>
        new WeatherForecast
        (
            DateOnly.FromDateTime(DateTime.Now.AddDays(index)),
            Random.Shared.Next(-20, 55),
            summaries[Random.Shared.Next(summaries.Length)]
        ))
        .ToArray();
    return forecast;
})
.WithName("GetWeatherForecast")
.WithOpenApi();

app.Run();

internal record WeatherForecast(DateOnly Date, int TemperatureC, string? Summary)
{
    public int TemperatureF => 32 + (int)(TemperatureC / 0.5556);
}
```

Agora, remova o código de exemplo para obter um canvas limpo. Aqui está a visualização "depois" do seu Program.cs:

```csharp
var builder = WebApplication.CreateBuilder(args);

// Add services to the container.
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

// Configure the HTTP request pipeline.
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();

app.Run();
```

Com nosso arquivo limpo, vamos criar nosso primeiro endpoint "Olá, Mundo". Adicione a seguinte linha ao seu arquivo Program.cs logo antes de `app.Run();`:

```csharp
app.MapGet("/person", () => "Hello Person");
```

Esta única linha de código define um endpoint completo de API. Ela usa o método MapGet, que recebe dois parâmetros principais:

- **A Rota**: O primeiro parâmetro, `"/person"`, é o caminho da URL para o endpoint.
- **O Handler**: O segundo parâmetro, `() => "Hello Person"`, é uma função lambda que define a ação a ser executada quando a rota é solicitada. Neste caso, simplesmente retorna a string "Hello Person".

**Dica Opcional**: Domar seus Abas do Navegador Por padrão, executar seu projeto abre uma nova aba do navegador toda vez. Se você achar isso irritante, pode mudar. Abra o arquivo Properties/launchsettings.json e mude a propriedade launchBrowser de `true` para `false`. Isso impedirá que uma nova aba seja aberta a cada execução, permitindo que você reutilize a mesma aba para testes.

À medida que nossa API crescer, colocar toda nossa lógica diretamente em Program.cs ficará confuso. Vamos introduzir uma maneira melhor de organizar nosso código.

------

## 2. Estruturando seu Código: Rotas e Modelos

Um projeto bem estruturado é mais fácil de navegar e manter. Começaremos separando nossas definições de rota e depois criaremos um modelo de dados para representar uma "Pessoa".

### 2.1. Refatorando Rotas para Clareza

Colocar toda sua lógica de endpoint diretamente em Program.cs pode rapidamente levar a um arquivo confuso e ilegível. Uma abordagem muito mais limpa é agrupar rotas relacionadas em sua própria classe dedicada. Aqui é onde as coisas ficam realmente interessantes.

1. Crie uma nova pasta em seu projeto chamada `routes`.
2. Dentro da pasta `routes`, crie uma nova classe estática chamada `PersonRoute.cs`.

Esta nova classe será responsável por uma única coisa: definir os endpoints relacionados a uma Pessoa. Isso se alinha com o Princípio da Responsabilidade Única, um conceito fundamental de design de software que ajuda a manter nosso código limpo e mantível.

Usaremos um poderoso recurso do C# chamado Método de Extensão para registrar nossas rotas. Isso mantém Program.cs arrumado e mantém um estilo de codificação "fluente" (por exemplo, `app.Something().AnotherThing()`).

Adicione o seguinte código ao seu novo arquivo PersonRoute.cs:

```csharp
namespace Person.routes;

public static class PersonRoute
{
    public static void PersonRoutes(this WebApplication app)
    {
        app.MapGet("/person", () => "Hello Person");
    }
}
```

A palavra-chave `this` antes de `WebApplication app` é o que transforma isso em um método de extensão. Ela "estende" a classe WebApplication com nosso novo método PersonRoutes.

Agora, volte ao Program.cs e substitua a linha `app.MapGet(...)` por uma única e limpa chamada ao nosso novo método de extensão. Não se esqueça de adicionar a diretiva `using Person.routes;` no topo do arquivo!

```csharp
// In Program.cs
using Person.routes; // Add this using directive!

// ... other code ...

app.PersonRoutes(); // Replace app.MapGet(...) with this line

app.Run();
```

Se você executar a aplicação agora, ela se comportará exatamente igual. Mas veja como este código fica limpo! Nosso Program.cs já está muito melhor organizado.

### 2.2. Definindo o Modelo de Dados Person

Em software, um "modelo" é uma classe que representa a estrutura de seus dados. É o blueprint para as informações que sua aplicação gerenciará. Para este projeto, precisamos de um modelo para representar uma pessoa.

1. Crie uma nova pasta em seu projeto chamada `models`.
2. Dentro da pasta `models`, crie uma nova classe chamada `PersonModel.cs`.

Nosso PersonModel terá duas propriedades, cada uma com uma escolha de design específica:

| Propriedade | Tipo   | Justificativa de Design (O "Por quê")                        |
| :---------- | :----- | :----------------------------------------------------------- |
| Id          | Guid   | Selecionado por sua exclusividade global, o que ajuda a evitar conflitos de ID, especialmente durante migrações de dados. Um novo Guid pode ser gerado em qualquer lugar sem conflitar com entradas do banco de dados. |
| Name        | string | O nome da pessoa. Terá um set privado para garantir que a propriedade só possa ser alterada por métodos dentro da classe PersonModel, uma boa prática para controle e encapsulamento. |

Adicione o seguinte código ao PersonModel.cs. Isso inclui as propriedades e um construtor para garantir que cada objeto PersonModel seja criado em um estado válido.

```csharp
namespace Person.models;

public class PersonModel
{
    public Guid Id { get; init; }
    public string Name { get; private set; }

    public PersonModel(string name)
    {
        Id = Guid.NewGuid();
        Name = name;
    }
}
```

Usando um construtor, garantimos que um PersonModel não pode ser criado sem um nome e que sempre terá um Id único desde o momento em que é instanciado. A palavra-chave `init` na propriedade Id também é importante—ela torna a propriedade imutável após o objeto ser criado, garantindo que não possa ser alterada acidentalmente mais tarde no código.

Agora que temos uma estrutura para nossos dados, vamos nos preparar para armazená-los em um banco de dados.

------

## 3. Conectando a um Banco de Dados com Entity Framework Core

Precisamos de uma maneira de salvar, recuperar e gerenciar nossos objetos PersonModel. É aqui que Entity Framework (EF) Core entra. EF Core é um Mapeador Objeto-Relacional (ORM) que atua como uma ponte, permitindo-nos interagir com um banco de dados usando código C# familiar em vez de escrever consultas SQL brutas. Para este projeto, usaremos SQLite, um banco de dados leve, sem servidor e baseado em arquivo que é perfeito para desenvolvimento e aprendizado.

### 3.1. Instalando EF Core e SQLite

Antes de adicionar os pacotes, é importante entender a abordagem que estamos adotando: desenvolvimento Code-First. Este paradigma nos permite definir a estrutura de nosso banco de dados usando classes C# (como nosso PersonModel). EF Core então lê essas classes e gera automaticamente o esquema e as tabelas do banco de dados para nós. Não precisamos escrever uma única linha de SQL! É isso que torna as migrações tão poderosas.

Agora, vamos adicionar as ferramentas e pacotes necessários ao nosso projeto via CLI do .NET.

1. Instale a ferramenta de linha de comando do EF Core. Esta é uma ferramenta global que oferece comandos para gerenciar migrações de banco de dados.
2. Adicione os pacotes de projeto necessários. Este único comando instala a biblioteca EF principal, o provedor SQLite que permite ao EF Core se comunicar com um banco de dados SQLite, e as ferramentas de tempo de design necessárias para migrações.

### 3.2. Criando o Contexto do Banco de Dados

DbContext é a classe mais importante em EF Core. Representa uma sessão com o banco de dados e atua como a principal ponte entre seus modelos C# e as tabelas de banco de dados reais.

1. Crie uma nova pasta em seu projeto chamada `data`.
2. Dentro da pasta `data`, crie uma nova classe chamada `PersonContext` que herda de `DbContext`.

Adicione o seguinte código ao PersonContext.cs:

```csharp
using Microsoft.EntityFrameworkCore;
using Person.models;

namespace Person.data;

public class PersonContext : DbContext
{
    // This DbSet represents the "People" table in the database.
    public DbSet<PersonModel> People { get; set; }

    // This method configures the database to be used for this context.
    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        optionsBuilder.UseSqlite("Data Source=person.sqlite");
    }
}
```

Aqui está o que este código faz:

- **DbSet People**: Esta propriedade diz ao EF Core que queremos uma tabela chamada People para armazenar nossos objetos PersonModel.
- **OnConfiguring**: Este método é sobrescrito para configurar a conexão do banco de dados. Estamos dizendo ao EF Core para usar SQLite com uma string de conexão que aponta para um arquivo local chamado person.sqlite.

### 3.3. Registrando e Migrando o Banco de Dados

Nossa aplicação precisa saber que o PersonContext existe e como criá-lo. Fazemos isso registrando-o com o contêiner de injeção de dependência (DI) da aplicação.

1. Em Program.cs, adicione a seguinte linha antes de `var app = builder.Build();`:
2. Não se esqueça de adicionar a diretiva `using Person.data;` no topo do arquivo!

Agora, podemos criar nosso esquema de banco de dados. Uma migração de banco de dados é um arquivo contendo código que descreve mudanças em seu esquema de banco de dados (como criar ou modificar tabelas). Permite que você controle a versão de sua estrutura de banco de dados exatamente como você controla a versão de seu código-fonte.

1. Execute o seguinte comando em seu terminal para criar a migração inicial. Este comando inspeciona seu PersonContext e PersonModel e gera o código necessário para criar a tabela People.
2. Executar este comando cria uma nova pasta Migrations em seu projeto. Dentro, você encontrará um arquivo com um timestamp e o nome "Initial". Este arquivo contém dois métodos principais: `Up()` e `Down()`. O método `Up()` contém o código para aplicar a mudança (por exemplo, CreateTable), enquanto o método `Down()` contém o código para revertê-la (por exemplo, DropTable). Esta estrutura é o que torna possível o controle de versão do banco de dados.
3. Finalmente, aplique a migração ao banco de dados. Este comando executa o método `Up()` em nosso arquivo de migração, o que criará o arquivo person.sqlite e a tabela People dentro dele.

Após executar esses comandos, você verá um novo arquivo person.sqlite na raiz de seu projeto. Nosso banco de dados está pronto! É hora de construir os endpoints de API para interagir com ele.

------

## 4. Construindo os Endpoints CRUD

Para manter nossas definições de rota limpas e evitar repetir o prefixo `/person` para cada endpoint, usaremos MapGroup. Este poderoso recurso de Minimal APIs nos permite definir um prefixo comum para um grupo de endpoints relacionados, mantendo nosso código limpo e aderindo ao princípio DRY (Não Repita a Si Mesmo).

Em PersonRoute.cs, modifique o método PersonRoutes para usar MapGroup:

```csharp
// In PersonRoute.cs
public static void PersonRoutes(this WebApplication app)
{
    var route = app.MapGroup("/person");

    // All our endpoints (POST, GET, PUT, DELETE) will be defined here using 'route'
}
```

### 4.1. Create: O Endpoint POST

Agora vem a parte divertida: vamos criar um endpoint que permite a um cliente enviar dados para nossa API para criar uma nova pessoa no banco de dados.

Para lidar com dados de entrada de forma limpa, usaremos um record como um simples Objeto de Transferência de Dados (DTO). Nomeamos-o PersonRequest porque seu trabalho específico é modelar os dados que entram em nossa API em uma requisição. Um record é perfeito para isso porque é leve e projetado para transportar dados.

Na sua pasta models, crie um novo arquivo PersonRequest.cs com o seguinte código:

```csharp
namespace Person.models;

public record PersonRequest(string Name);
```

Agora, vamos construir o endpoint POST em PersonRoute.cs.

```csharp
// Inside the PersonRoutes method in PersonRoute.cs...
// Be sure to add using directives for Person.models and Person.data!
route.MapPost("", async (PersonRequest request, PersonContext context) =>
{
    // Create a new PersonModel instance from the request data
    var person = new PersonModel(request.Name);

    // Add the new person to the database context
    await context.People.AddAsync(person);
    
    // Save the changes to the database
    await context.SaveChangesAsync();
    
    // Return a 201 Created response with the new person's data
    return Results.Created($"/person/{person.Id}", person);
});
```

**Como Testar com Swagger**

1. Execute sua aplicação.
2. Na UI do Swagger, expanda o endpoint POST /person.
3. Clique em "Try it out".
4. No corpo da requisição, insira um nome (por exemplo, `{"name": "Henrique Giaretta"}`).
5. Clique em "Execute". Você deve receber uma resposta 201 Created contendo o novo objeto person, completo com seu ID único.

### 4.2. Read: O Endpoint GET

Este endpoint recuperará uma lista de todas as pessoas atualmente armazenadas no banco de dados.

Adicione o seguinte código para o endpoint GET em PersonRoute.cs:

```csharp
// Inside the PersonRoutes method...
route.MapGet("", async (PersonContext context) =>
{
    // Retrieve all people from the database
    var people = await context.People.ToListAsync();

    // Wrap the data in a standard HTTP 200 OK response
    return Results.Ok(people);
});
```

Este endpoint usa `ToListAsync()` para buscar de forma assíncrona todos os registros da tabela People. `Results.Ok(people)` é um método auxiliar que formata corretamente a resposta com um código de status HTTP 200 e inclui a lista de pessoas no corpo da resposta.

**Como Testar com Swagger**

1. Execute sua aplicação.
2. Expanda o endpoint GET /person.
3. Clique em "Try it out".
4. Clique em "Execute". O corpo da resposta deve mostrar um array JSON contendo a pessoa que você criou na etapa anterior.

### 4.3. Update: O Endpoint PUT

Este endpoint nos permitirá modificar o nome de uma pessoa existente usando seu ID único.

A rota `"{id:guid}"` define um parâmetro que captura o ID da pessoa da URL.

Adicione o seguinte código para o endpoint PUT em PersonRoute.cs:

```csharp
// Inside the PersonRoutes method...
route.MapPut("{id:guid}", async (Guid id, PersonRequest request, PersonContext context) =>
{
    // Find the person in the database by their ID
    var person = await context.People.FirstOrDefaultAsync(p => p.Id == id);

    // If the person doesn't exist, return a 404 Not Found response
    if (person is null)
    {
        return Results.NotFound();
    }

    // Call a dedicated method on the model to perform the update
    person.ChangeName(request.Name);

    // Save the changes to the database
    await context.SaveChangesAsync();

    // Return the updated person object
    return Results.Ok(person);
});
```

Para fazer isso funcionar, precisamos adicionar o método ChangeName à nossa classe PersonModel. Isso respeita o princípio de encapsulamento, já que o modelo em si é responsável por lidar com suas mudanças de estado.

Abra PersonModel.cs e adicione este método:

```csharp
// Inside PersonModel.cs
public void ChangeName(string name)
{
    Name = name;
}
```

Este método é a única maneira de alterar o nome da pessoa de fora da classe, o que é resultado direto da definição da propriedade Name com um set privado. Isso nos dá controle total sobre como o estado de nosso objeto é modificado.

**Como Testar com Swagger**

1. Primeiro, use o endpoint GET para recuperar a lista de pessoas e copie o id da pessoa que você deseja atualizar.
2. Expanda o endpoint PUT /person/{id}.
3. Clique em "Try it out".
4. Cole o id copiado no campo de parâmetro id.
5. No corpo da requisição, forneça o novo nome (por exemplo, `{"name": "Carlos"}`).
6. Clique em "Execute". A resposta deve mostrar o objeto person atualizado. Você pode verificar a mudança usando o endpoint GET novamente.

### 4.4. Delete: O Endpoint DELETE

Este endpoint marcará o registro de uma pessoa como inativo.

**Hard Delete vs. Soft Delete** Um hard delete remove permanentemente um registro do banco de dados (`DELETE FROM People...`). Um soft delete, que implementaremos, preserva o registro para fins históricos, mas o marca como inativo. Esta é uma prática comum e muitas vezes preferida em aplicações do mundo real porque preserva a integridade dos dados, permite auditoria e torna possível "desdelete" de registros se necessário. Para nosso tutorial, vamos fazer um "soft delete" alterando o nome da pessoa para "deactivated".

Adicione o seguinte código para o endpoint DELETE em PersonRoute.cs:

```csharp
// Inside the PersonRoutes method...
route.MapDelete("{id:guid}", async (Guid id, PersonContext context) =>
{
    // Find the person in the database by their ID
    var person = await context.People.FirstOrDefaultAsync(p => p.Id == id);

    // If the person doesn't exist, return a 404 Not Found response
    if (person is null)
    {
        return Results.NotFound();
    }

    // Call a method on the model to set its state to inactive
    person.SetInactive();

    // Save the changes to the database
    await context.SaveChangesAsync();

    return Results.Ok(person);
});
```

Finalmente, adicione o método SetInactive ao PersonModel.cs:

```csharp
// Inside PersonModel.cs
public void SetInactive()
{
    Name = "deactivated";
}
```

**Como Testar com Swagger**

1. Use o endpoint GET para obter o id de uma pessoa que você deseja deletar.
2. Expanda o endpoint DELETE /person/{id}.
3. Clique em "Try it out".
4. Cole o id no campo de parâmetro.
5. Clique em "Execute". A resposta mostrará a pessoa com seu nome alterado para "deactivated".

------

## 5. Conclusão: Sua Jornada Continua

Parabéns! Você construiu com sucesso uma API CRUD completa e funcional do zero. Você começou com uma pasta vazia e terminou com um serviço de back-end funcionando que pode criar, ler, atualizar e deletar dados em um banco de dados.

Ao longo do caminho, você aprendeu várias habilidades-chave:

- Configurar e estruturar um projeto .NET 8 Minimal API.
- Definir modelos de dados e organizar rotas com métodos de extensão.
- Usar Entity Framework Core e SQLite para persistência de dados com uma abordagem Code-First.
- Criar um esquema de banco de dados com migrações do EF Core.
- Implementar todas as quatro operações CRUD (POST, GET, PUT, DELETE).
- Testar seus endpoints de API de forma interativa usando Swagger.

Como próximo passo em sua jornada, você pode explorar CancellationToken. É um padrão padrão em C# assíncrono moderno usado para construir aplicações mais robustas e resilientes. É passado através de chamadas de método para sinalizar que uma operação deve ser cancelada. Isso é crítico para tornar as aplicações responsivas e evitar vazamentos de recursos, especialmente se um usuário se afasta de uma página enquanto uma consulta de banco de dados de longa execução está sendo executada.

Você agora tem uma base sólida. Continue experimentando, continue construindo e continue sua jornada de herói desenvolvedor!

#API, #MinimalAPI