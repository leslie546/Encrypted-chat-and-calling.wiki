<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no" />
<title>Simple Encrypted Chat & Call</title>
<style>
  body, html {
    margin:0; padding:0; height:100%;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: linear-gradient(135deg, #5a86ff, #6ad1ff);
    color: #fff;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: flex-start;
    padding: 10px;
    user-select: none;
  }
  h1 {
    margin-bottom: 10px;
    font-weight: 700;
    text-shadow: 0 0 8px rgba(0,0,0,0.3);
    font-size: 24px;
  }
  #app {
    background: rgba(255,255,255,0.12);
    border-radius: 16px;
    box-shadow: 0 8px 24px rgba(0,0,0,0.2);
    width: 100%;
    max-width: 400px;
    height: 600px;
    display: flex;
    flex-direction: column;
    overflow: hidden;
  }
  #room-section {
    padding: 16px;
    background: rgba(0,0,0,0.08);
    border-bottom: 1px solid rgba(255,255,255,0.1);
    display:flex;
    flex-direction: column;
    gap: 8px;
  }
  label {
    font-size: 14px;
    font-weight: 600;
    text-shadow: 0 0 3px rgba(0,0,0,0.4);
  }
  input[type=text] {
    padding: 10px 14px;
    border-radius: 12px;
    border: none;
    font-size: 16px;
    font-family: inherit;
    background: rgba(255,255,255,0.3);
    color: #fff;
    box-shadow: inset 1px 1px 6px rgba(0,0,0,0.2);
  }
  input[type=text]:focus {
    outline: none;
    background: rgba(255,255,255,0.5);
  }
  button {
    padding: 12px;
    border: none;
    border-radius: 20px;
    background: #1d7bff;
    color: white;
    font-weight: 700;
    font-size: 16px;
    cursor: pointer;
    box-shadow: 0 4px 14px rgba(29,123,255,0.7);
    user-select: none;
    transition: background 0.3s ease;
  }
  button:disabled {
    background: #666;
    cursor: not-allowed;
    box-shadow: none;
  }
  button:hover:enabled {
    background: #255fcc;
  }
  #chat-section {
    flex-grow: 1;
    background: rgba(255,255,255,0.07);
    display: flex;
    flex-direction: column;
  }
  #messages {
    flex-grow: 1;
    overflow-y: auto;
    padding: 12px 16px;
    font-size: 15px;
  }
  .message {
    margin-bottom: 10px;
    max-width: 70%;
    padding: 10px 16px;
    border-radius: 16px;
    word-wrap: break-word;
    box-shadow: 0 1px 6px rgba(0,0,0,0.2);
    user-select: text;
  }
  .message.self {
    background: #2571ff;
    align-self: flex-end;
    border-bottom-right-radius: 4px;
    box-shadow: 0 3px 9px rgba(0,0,0,0.3);
  }
  .message.peer {
    background: rgba(255,255,255,0.