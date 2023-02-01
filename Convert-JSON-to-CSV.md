**Convert JSON to CSV and vice versa**

```
import React, { useState } from "react";
import Papa from "papaparse";

function App() {
  const [jsonData, setJsonData] = useState([
    { name: "John", age: 25, city: "New York" },
    { name: "Jane", age: 30, city: "London" },
  ]);
  const [csvData, setCsvData] = useState(null);

  const handleConvertToCsv = () => {
    const csv = Papa.unparse(jsonData);
    setCsvData(csv);
  };

  const handleDownloadCsv = () => {
    const blob = new Blob([csvData], { type: "text/csv" });
    const link = document.createElement("a");
    link.href = URL.createObjectURL(blob);
    link.download = "data.csv";
    link.click();
  };

  return (
    <div>
      <button onClick={handleConvertToCsv}>Convert to CSV</button>
      {csvData ? (
        <button onClick={handleDownloadCsv}>Download CSV</button>
      ) : (
        "No CSV data"
      )}
    </div>
  );
}

export default App;
```

```
import React, { useState } from "react";
import Papa from "papaparse";

function App() {
  const [jsonData, setJsonData] = useState(null);

  const handleFileUpload = (event) => {
    const file = event.target.files[0];
    Papa.parse(file, {
      header: true,
      complete: function (results) {
        setJsonData(results.data);
      },
    });
  };

  return (
    <div>
      <input type="file" onChange={handleFileUpload} />
      {jsonData ? (
        <pre>{JSON.stringify(jsonData, null, 2)}</pre>
      ) : (
        "No JSON data"
      )}
    </div>
  );
}

export default App;
```

