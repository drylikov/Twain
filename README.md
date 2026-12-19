






















































































































































































































# Twain

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Haskell](https://img.shields.io/badge/Haskell-5e5086?logo=haskell&logoColor=white)
[![Build](https://github.com/drylikov/Twain/actions/workflows/ci.yml/badge.svg)](https://github.com/drylikov/Twain/actions/workflows/ci.yml)

Tiny web application framework for [WAI](https://hackage.haskell.org/package/wai).

Twain gives you just enough structure to build web apps on top of WAI without
pulling in a full framework: routing, parameter parsing, and an `Either`-like
monad for composing responses.

## Features

- **`ResponderM`** — compose responses with `do` notation.
- **Middleware routing** — path captures decompose `ResponderM` into `Middleware`.
- **Parameter parsing** — from cookies, path, query string, and request body.
- **Helpers** — redirects, headers, status codes, and error responses.
- Lightweight and WAI-native by design.

## Quick start

```haskell
{-# LANGUAGE OverloadedStrings #-}

module Main where

import Network.Wai.Handler.Warp (run)
import Web.Twain

main :: IO ()
main = do
  run 8080 $
    foldr ($) (notFound missing) routes

routes :: [Middleware]
routes =
  [ get  "/"             index
  , post "/echo/:name"   echoName
  ]

index :: ResponderM a
index = send $ html "Hello World!"

echoName :: ResponderM a
echoName = do
  name <- param "name"
  send $ html $ "Hello, " <> name

missing :: ResponderM a
missing = send $ html "Not found..."
