`    public class CreatedByUserListener : IInterpretBeforeCreate<IHasCreator>`
    `{`
        `public IHasCreator InterpretBeforeCreate(IHasCreator entity, IContextInfo context)`
        `{`
            `var user = context.GetFullEntitySet<User>().FirstOrDefault(a => a.LoginName == context.Identity.Name);`
            `entity.CreatedByUser = user;`

            `return entity;`
        `}`
    `}`