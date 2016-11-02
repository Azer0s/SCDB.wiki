# Basic Database Configuration

```
CREATE TABLE [dbo].[Object] (
    [Id]   VARCHAR (36)  NOT NULL,
    [Name] VARCHAR (MAX) NOT NULL,
    PRIMARY KEY CLUSTERED ([Id] ASC)
);
```

```
CREATE TABLE [dbo].[Subject] (
    [Id]    VARCHAR (36)  NOT NULL,
    [Name ] VARCHAR (MAX) NOT NULL,
    PRIMARY KEY CLUSTERED ([Id] ASC)
);
```

```
CREATE TABLE [dbo].[Verb] (
    [Id]   VARCHAR (36)  NOT NULL,
    [Name] VARCHAR (MAX) NOT NULL,
    PRIMARY KEY CLUSTERED ([Id] ASC)
);
```

```
CREATE TABLE [dbo].[Entries] (
    [Subject] VARCHAR (36) NOT NULL,
    [Verb]    VARCHAR (36) NOT NULL,
    [Object]  VARCHAR (36) NOT NULL,
    PRIMARY KEY CLUSTERED ([Subject] ASC, [Verb] ASC, [Object] ASC),
    CONSTRAINT [SubjectToSubject] FOREIGN KEY ([Subject]) REFERENCES [dbo].[Subject] ([Id]),
    CONSTRAINT [VerbToVerb] FOREIGN KEY ([Verb]) REFERENCES [dbo].[Verb] ([Id]),
    CONSTRAINT [ObjectToObject] FOREIGN KEY ([Object]) REFERENCES [dbo].[Object] ([Id])
);
```

# Default Insert Statement

```
IF NOT EXISTS(SELECT 1 FROM Verb WHERE Verb.Name=@Verb) 
BEGIN
	INSERT INTO Verb VALUES (NEWID(), @Verb);
END
IF NOT EXISTS (SELECT 1 FROM Subject WHERE Subject.Name=@Subject)
BEGIN
	INSERT INTO Subject VALUES (NEWID(), @Subject);
END
IF NOT EXISTS( SELECT 1 FROM Object WHERE Object.Name=@Object)
BEGIN
	INSERT INTO Object VALUES (NEWID(), @Object);
END
```

# Default Select Statement

```
SELECT Subject.Name
FROM Entries JOIN Subject ON Entries.Subject=Subject.Id
WHERE Entries.Verb = (SELECT Verb.Id FROM Verb WHERE Verb.Name=@Verb) 
AND Entries.Object=(SELECT Object.Id FROM Object WHERE Object.Name=@Object);
```


