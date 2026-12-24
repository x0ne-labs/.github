# x0ne

Your data stays private.

x0ne runs open models inside confidential machines. Your browser, or x0ne-proxy, checks a proof signed by the hardware before a question is sent.

## Try it

| | |
|---|---|
| [**x0ne.ai**](https://x0ne.ai) | x0ne private chat is end-to-end encrypted. It protects your data privacy. Open models, in your browser. |
| [**x0ne API**](https://x0ne.co/inference) | With x0ne-proxy, x0ne API is end-to-end encrypted. x0ne-proxy runs on your Linux machine (x86-64). It checks the machine that will answer, encrypts each question for it, and gives your tools a local address in the OpenAI format. |

## Read the code

| Project | What it is | Status |
|---|---|---|
| [**x0ne Engine**](https://github.com/x0ne-labs/x0ne-Engine) | The inference engine, the verifier and x0ne-proxy. | Beta |
| [**x0ne OS**](https://github.com/x0ne-labs/x0ne-OS) | The system inside our confidential machines, based on Debian. This is the recipe of its image: we rebuilt it and got the same one, byte for byte. | Image 0.2.17 |

Each README says what is proven and what is still missing.

## Security

Report a vulnerability through the `SECURITY.md` of the repository concerned. Please do not open a public issue.

[x0ne.ai](https://x0ne.ai) · [x0ne.co](https://x0ne.co) · [contact@x0ne.co](mailto:contact@x0ne.co)
