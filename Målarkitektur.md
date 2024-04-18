# Tekniska komponenter

Då noQ har en hög omsättning av deltagare så har vi beslutat att använda en begränsad tech-stack. För front-end använder vi oss av [React](https://github.com/facebook/react) och för back-end använder vi oss av [Python](https://www.python.org/). Om en database behöver användas i någon av våra tjänster så använder vi [PostgreSQL](https://www.postgresql.org/).

Vi förutsätter att alla tjänster som byggs också innehåller stöd för att paketera som en container bild som är kompatibel med Kubernetes.

# Infrastruktur

Så fort en tjänst ska exponeras för en slutanvändare så behöver den först driftas inom den Microsoft Azure miljö som finns uppsatt för noQ. Vi använder oss av Microsoft datacenter 'Sweden Central' och alla tjänster hostas på [Azure Container Apps](https://azure.microsoft.com/en-us/products/container-apps) som är en fullt managerad Kubernetes miljö.

- All källkod för noQ hanteras via GitHub och organisationen noQ-sweden.

# Säkerhet

När en tjänst ska exponeras för en slutanvändare så behöver följande ha dokumenterats och uppfyllas:

- Hur eventuella känsligt data kommer hanteras och sparas över tid.
- Tjänsten implementerar stöd av säkerhetsåtgärder som HTTPS, användarautentisering och auktorisering samt datakryptering.
- All källkod som används granskas av GitHub Advanced Security processen innan den publiceras till en produktionmiljö.
