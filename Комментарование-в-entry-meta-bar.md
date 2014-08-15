## isLogged=true

| --                           | isEntryPage=false | isEntryPage=true |   
|------------------------------|---------|------------------------|        
| totalCommentsCount>0, isLogged==true | Прокомментировать в мета, форма скрыта, при клике открывается форма | в мета пусто, форма открыта |
| totalCommentsCount==0, isLogged=true | Прокомментировать в мета, форма скрыта, при клике открывается форма | в мета пусто, формы открыта |

## isLogged=false

| --                           | isEntryPage=false | isEntryPage=true |   
|------------------------------|---------|------------------------|        
| totalCommentsCount>0, isLogged=false | 12 комментариев в мета, форма скрыта | в мета пусто, формы нет |
| totalCommentsCount==0, isLogged=false | в мета ничено нет, комментов нет, формы  нет | в мета пусто, формы нет |

