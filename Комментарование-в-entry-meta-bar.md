| --                           | isEntryPage=false | isEntryPage=true |   
|------------------------------|---------|------------------------|        
| totalCommentsCount>0, isLogged==true | Прокомментировать в мета, форма скрыта, при клике открывается форма | форма открыта |
| totalCommentsCount>0, isLogged=false | 12 комментариев в мета, форма скрыта | формы нет |
| totalCommentsCount==0, isLogged=true | Прокомментировать в мета, форма скрыта, при клике открывается форма | формы открыта |
| totalCommentsCount==0, isLogged=fakse | в мета ничено нет, комментов нет, формы  нет | формы нет |

