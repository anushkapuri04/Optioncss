body {
  font-family: 'Inter' ,Arial, sans-serif;
  margin:0;
  padding: 20px;
  line-height: 1.6;
  transition: background-color 0.3s ease, color 0.3s ease;
}

h2 {
  text-align: center;
  margin-bottom: 25px;
  font-weight: 600;
  letter-spacing: 0.5px;
  transition: color 0.3s ease;
}

section {
  border-radius: 10px;
  padding: 20px;
  margin-bottom: 20px;
  transition: transform 0.2s ease, box-shadow 0.2s ease, background-color 0.3s ease;
  display: flex;
  flex-direction: column;
  gap: 12px;
}
section:hover {
  transform: translateY(-3px);
}
button {
  padding: 10px,20px;
  width: 200px;
  font-size: 16px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-weight: 500;
  transition: background-color 0.3s ease, transform 0.2s ease;
}
button:hover {
  transform: translateY(-1px);
}
button:active {
  transform: scale(0.98);
}
#importfile{ 
  width: 200px;
  padding: 8px;
  font-size: 15px;
}
#importBtn{
  margin-left: 10px;
  width: 120px;
}
#clearBtn{
  width: 200px;
}
#message {
  margin-top: 12px;
  font-weight: 600;
  padding: 10px 12px;
  border-radius: 6px;
  border-left-width: 4px;
  border-left-style: solid;
  transition: all 0.3s ease;
}
@media (prefers-color-scheme: light) {
  body {
    background-color: #eef1f7;
    color: #2c2c2c;
  }
  h2 {
    color: #1e3a8a;
  }
  section {
    background-color: #ffffff;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.08);
  }
  section:hover {
    box-shadow: 0 6px 12px rgba(0, 0, 0, 0.12);
  }
  button {
    background-color: #4e73df;
    color: #fff;
  }
  button:hover {
    background-color: #375acb;
  }
  #message {
    color: #1d9b47;
    background-color: #e6f7ed;
    border-left-color: #1d9b47;
  }
  ::-webkit-scrollbar-thumb {
    background-color: #c1c1c1;
  }
  ::-webkit-scrollbar-thumb:hover {
    background-color: #9e9e9e;
  }
}
@media (prefers-color-scheme: dark) {
  body {
    background-color: #121418;
    color: #e4e6eb;
  }
  h2 {
    color: #9db9ff;
  }
  section {
    background-color: #1e2127;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.3);
  }
  section:hover {
    box-shadow: 0 6px 14px rgba(0, 0, 0, 0.4);
  }
  button {
    background-color: #4e73df;
    color: #fff;
  }
  button:hover {
    background-color: #6788ff;
  }
  #message {
    color: #3de37d;
    background-color: #1b2a1f;
    border-left-color: #3de37d;
  }
  ::-webkit-scrollbar {
    width: 10px;
  }
  ::-webkit-scrollbar-track {
    background: #1a1c21;
  }
  ::-webkit-scrollbar-thumb {
    background-color: #333643;
    border-radius: 10px;
  }
  ::-webkit-scrollbar-thumb:hover {
    background-color: #4e73df;
  }
}
