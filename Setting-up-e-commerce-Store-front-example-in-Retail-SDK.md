Initial setup

1. Go to RetailSDK\SampleExtensions\OnlineStore
2. Open the solution in Visual Studio
3. Open web.config
4. Find app settings and update RetailServerRoot to the DEV box's url (https://<yourboxurl>devret.cloudax.dynamics.com/Commerce)
> <appSettings>
>     <add key="StoreFront_ShoppingCartExpiryTerm" value="3" />
>     <add key="Images_Location" value="" />
>     <add key="RetailServerRoot" value="https://usnconeboxax1ret.cloud.onebox.dynamics.com/Commerce" />
>     <add key="RetailServerMaxPageSize" value="1000" />
>     <add key="OperatingUnitNumber" value="068" />
>     <add key="ValidationSettings:UnobtrusiveValidationMode" value="None" />
>     <add key="IncludeNonCataloguedProductsByDefault" value="false" />
>   </appSettings>
5. Repeat the same in Config template web.config