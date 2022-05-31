### Create custom hook

```
import { useEffect, useState } from "react";
import "./styles.css";
import axios from "axios";

const useAPI = ({api, method }) => {
  const [res, setRes] = useState(null);
  const [err, setErr] = useState("");

  const fetchApi = () => {
    axios[method](api.api)
      .then((response) => {
        console.log(response.data, "res");
        setRes(response.data);
      })
      .catch((error) => {
        setErr(error);
      });
  };

  useEffect(() => {
    fetchApi();
  }, []);
  return { res, err };
};

export default useAPI;
```

Now this custom is available in entire project. This can be use as any react hook features.
```
import { useEffect, useState } from "react";
import UseAPI from "./useAPI";

export default function App() {
  const { res, err } = UseAPI({
    api: "https://picsum.photos/v2/list?page=2&limit=10",
    method: 'get',
  });
  const [data, setData] = useState({});

  useEffect(() => {
    if (res) {
      setData(res);
    }
  }, [res]);
  console.log(data, "data");
  return (
    <div className="App">
      <h1>Hello React</h1>
    </div>
  );
}
```