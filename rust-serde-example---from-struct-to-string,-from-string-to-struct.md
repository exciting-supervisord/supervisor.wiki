code

```
use serde::{Deserialize, Serialize};

#[derive(Deserialize, Serialize, Debug)]
struct Request {
    method: String,
    args: Vec<String>,
}

impl Request {
    fn new() -> Self {
        Request {
            method: "start".to_owned(),
            args: vec!["asdf".to_owned(), "qwer".to_owned()],
        }
    }
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let req = Request::new();

    let s = serde_json::to_string(&req)?;

    println!("struct to string: {}", s);

    let req: Request = serde_json::from_str(s.as_str())?;

    println!("string to struct: {:?}", req);

    Ok(())
}

```

toml

[dependencies]
serde = { version = "1.0.152", features = ["derive"] }
