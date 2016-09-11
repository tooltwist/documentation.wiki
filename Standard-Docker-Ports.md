The ports used for Docker containers take the form _\<process id\>\<suffix\>_, where _suffix_ is one of the following:

> ***Application***  
> 00 - web site  
> 05 - API  
>  
> ***Infrastructure***  
> 11 - database  
> 12 - database web interface  
> 13 - cache (REDIS, Elastic Cache)  
> 14 - search (SOLR, Elastic Search)  
>  
> ***Services***  
> 15 - TTAuth  
> 16 - Crowdhound  
> 17 - TEA  

> ***Testing & Monitoring***  
> 20 - Selenium  
> 21 - Prometheus monitoring  

For example the database port (11) for project _Drinkcircle_ (523) is _52311_.
