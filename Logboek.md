### Maandag 22 november

Vandaag begonnen we aan het nieuwe vak Frontend applications. We kregen eerst een uitleg van Vincent over Frameworks. Daarna begon Angelo met een uitleg/live coding sessie over React. Hij vertelde ons hoe React geinstalleerd kan worden en de basis functies van React.

Na de uitleg ging ik aan de slag met React. Ik installeerde een React App in mijn eigen Repo waarna ik een 'Hello World' maakte op mijn pagina met React.

### Dinsdag 23 november

Vandaag kregen we een uitleg van Angelo. Het ging over het gebruik van componenten in React. Componenten zijn herbruikbare stukjes code die gebruikt kunnen worden in elk scherm van het project.

Een voobeeld van een component:

```javascript
import { useContext } from "react"
import StarWarsContext from "../providers/StarWarsContext"

const Name = () => {
  const json = useContext(StarWarsContext)

  return <h1>{json?.name}</h1>
}

export default Name
```

Hiermee wordt de naam uit het `StarWarsContext` bestand gehaald en in de `h1` gezet. De naam kan nu hergebruikt worden op de volgende manier:

```javascript
import Name from "./components/Name"

export default function App() {
  return <Name />
}
```
