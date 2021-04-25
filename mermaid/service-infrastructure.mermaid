```mermaid
classDiagram
    Controller <-- ICommandExecutor
    Controller <-- IQueryExecutor
    Controller <-- IMapper

    ICommandExecutor <-- ICommandHandler~TCommand~
    IQueryExecutor <-- IQueryHandler~TQuery, TResult~

    ICommandHandler~TCommand~ <-- IMapper
    ICommandHandler~TCommand~ <-- IRepository~TEntity~

    IQueryHandler~TQuery, TResult~ <-- IMapper
    IQueryHandler~TQuery, TResult~ <-- IReadOnlyRepository~TEntity~

    class ICommandExecutor{
        ExecuteAsync(~TCommand~) Result
    }

    class IQueryExecutor{
        ExecuteAsync(~TResult~, ~TQuery~ query) Result~TResult~
    }

    class ICommandHandler~TCommand~{
        HandleAsync(~TCommand~ command) Result
    }
    
    class IQueryHandler~TQuery, TResult~{
        HandleAsync(~TQuery~ query) Result~TResult~
    }

    class IMapper{
        Map(~TFrom~ from, ~TTo~ to) ~TTo~
        Map(~TFrom~ from) ~TTo~
    }
```