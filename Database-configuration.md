`CREATE TABLE [dbo].[Object] (`
    `[Id]   VARCHAR (36)  NOT NULL,`
    `[Name] VARCHAR (MAX) NOT NULL,`
    `PRIMARY KEY CLUSTERED ([Id] ASC)`
`);`

`CREATE TABLE [dbo].[Subject] (`
    `[Id]    VARCHAR (36)  NOT NULL,`
    `[Name ] VARCHAR (MAX) NOT NULL,`
    `PRIMARY KEY CLUSTERED ([Id] ASC)`
`);`

`CREATE TABLE [dbo].[Verb] (`
    `[Id]   VARCHAR (36)  NOT NULL,`
    `[Name] VARCHAR (MAX) NOT NULL,`
    `PRIMARY KEY CLUSTERED ([Id] ASC)`
`);`

````CREATE TABLE [dbo].[Entries] (````
    ````[Subject] VARCHAR (36) NOT NULL,````
    ````[Verb]    VARCHAR (36) NOT NULL,````
    ````[Object]  VARCHAR (36) NOT NULL,````
    ````PRIMARY KEY CLUSTERED ([Subject] ASC, [Verb] ASC, [Object] ASC),````
    ````CONSTRAINT [SubjectToSubject] FOREIGN KEY ([Subject]) REFERENCES [dbo].[Subject] ([Id]),````
    ````CONSTRAINT [VerbToVerb] FOREIGN KEY ([Verb]) REFERENCES [dbo].[Verb] ([Id]),````
    ````CONSTRAINT [ObjectToObject] FOREIGN KEY ([Object]) REFERENCES [dbo].[Object] ([Id])````
````);````