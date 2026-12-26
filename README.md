# Asli Ya Nakli

You check signatures at a bank. The bank has bought a machine that knows nothing on Monday and is very good by Friday.

**Play it: https://shineyrbl-byte.github.io/asli-ya-nakli/**

![Asli Ya Nakli](screenshot.png)

## How to play

- Compare the cheque with three real signatures. Is it asli (real) or nakli (forged)?
- Eight cheques a day, five days. The forgers get better, and so does the machine.
- Afterwards, try to forge a signature yourself and see if the machine believes you.

## How it works

- The machine is a small convolutional neural network written from scratch, with no library. It really trains in your browser, on signatures the game invents.
- It starts at about 50% right, which is guessing, and reaches about 90% on people it has never seen.
- The orange and green squares come from covering the picture bit by bit to see where the machine changes its mind.
- The tests check the learning maths against a slow, direct measurement.

## Run it

Plain HTML, CSS and JavaScript. There is nothing to install or build.

```
npm run dev    # http://localhost:4190
npm test       # checks the rules
```
