code

```
use serde::{Deserialize, Serialize};

#[derive(Deserialize, Serialize, Debug)]
struct Request {
    method: String,
    args: Vec<String>,
}

type Response = Result<OutputMessage, Error>;
#[derive(Debug, Deserialize, Serialize)]
pub enum Error {
    FileFormat,
    Service,
    ProcessNotFound(String),
    ProcessNotRunning(String),
    ProcessAlreadyStarted(String),
}

#[derive(Debug, Deserialize, Serialize)]
pub struct OutputMessage {
    name: String,
    message: String,
}


impl Request {
    fn new() -> Self {
        Request {
            method: "start".to_owned(),
            args: vec!["asdf".to_owned(), "qwer".to_owned()],
        }
    }
}


impl std::fmt::Display for Error {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            Error::FileFormat => write!(f, "Invalid configuraion file."),
            Error::Service => write!(f, "Service temporary unavailable."),
            Error::ProcessNotFound(ref s) => write!(f, "{s}: no such process "),
            Error::ProcessNotRunning(ref s) => write!(f, "{s}: not running"),
            Error::ProcessAlreadyStarted(ref s) => write!(f, "{s}: already started"),
        }
    }
}

impl std::fmt::Display for OutputMessage {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "{}: {}", self.name, self.message)
    }
}


fn main() -> Result<(), Box<dyn std::error::Error>> {
    let req = Request::new();
    let s = serde_json::to_string(&req)?;
    println!("struct to string: {}", s);
    let req = serde_json::from_str::<Request>(s.as_str())?;
    println!("string to struct: {:?}", req);

    let err = Error::ProcessNotFound("asdf".to_owned());
    let s = serde_json::to_string(&err)?;
    println!("enum to string: {}", s);
    let err = serde_json::from_str::<Error>(s.as_str())?;
    println!("string to enum: {:?}", err);

    let result: Response = Ok(OutputMessage {
        name: "asdf".to_string(),
        message: "qwer".to_string(),
    });
    let s = serde_json::to_string(&result)?;
    println!("result to string: {}", s);
    let result = serde_json::from_str::<Response>(s.as_str())?;
    println!("string to result: {:?}", result);

    let result: Response = Err(Error::ProcessNotRunning("1234".to_string()));
    let s = serde_json::to_string(&result)?;
    println!("result to string: {}", s);
    let result = serde_json::from_str::<Response>(s.as_str())?;
    println!("result to string: {:?}", result);

    Ok(())
}
```

toml

[dependencies]
serde = { version = "1.0.152", features = ["derive"] }
