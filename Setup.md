## Setup no Linux
- **Não** usar as ferramentas de interface. As ferramentas estão desatualizadas e fazem o request em páginas que não existem mais.

![](iot_data.png)

### Flashing
- As instruções abaixo são retiradas [daqui](https://software.intel.com/en-us/flashing-firmware-on-your-intel-edison-board-linux)

Instalação do _dfu-util_
```
$ sudo apt-get install dfu-util
```

Crie um diretório e um subdiretório para o armazenamento da imagem:
```
$ mkdir edison
$ cd edison
$ mkdir image
```

No subdiretório criado para a imagem, faça o download da imagem mais recente em https://software.intel.com/iot/hardware/edison/downloads

Extraia os arquivos.
```
$ unzip iot-devkit-prof-dev-image-edison-20160606-patch.zip
```

Realize o flash rodando o script **como administrador**:
```
sudo ./flashall.sh
```

*Obs:  A página da intel não faz uso do `sudo`. Sem ele, o programa não é executado e não há nenhuma mensagem de erro que explique o motivo de forma clara.

Acesse a placa via comunicação serial (usei o ssh manager screen) e chame o comando `reboot` para reinicializá-la. **Sem esse reboot, o script `flashall` não executa corretamente**

Aguarde até que o script `flashall` seja concluído

### Configurações da placa
Acesse a placa via comunicação serial

```
$ sudo screen /dev/ttyUSB0 115200
```

Execute o comando `configure_edison --setup` e siga as instruções para definir um nome para a placa, uma senha e conectá-la à uma rede WiFi.

Após a conexão, o IP é exibido. Este IP pode ser utilizado para acessar a placa via ssh futuramente.
Outra forma de obtê-lo é através do comando `configure_edison --showWiFiIP`

Para listar as redes configuradas, utilize o comando `ifconfig`.

Mais informações [aqui](https://software.intel.com/en-us/connecting-your-intel-edison-board-using-wifi)

### Acesso via SSH
Para acessar a placa via ssh, basta chamar
```
$ ssh root@<número-do-ip>
```

ou

```
$ ssh root@<nome-da-placa>.local
```

### Instalação do Python 3
Informações encontradas [aqui](https://software.intel.com/en-us/blogs/2017/02/07/installing-python-36-on-your-intel-edison)

Por padrão, apenas o Python 2.7 está instalado. Para instalar o Python 3.6, acesse a placa e dentro dela, siga as instruções abaixo a partir do diretório `~`:

Faça o download do source do Python 3 e o extraia.
```
$ wget --no-check-certificate https://www.python.org/ftp/python/3.6.0/Python-3.6.0.tgz
$ tar -xvf Python-3.6.0.tgz
```

Mova para o diretório, chame o _configure_ e _make_
```
cd Python-3.6.0/  
./configure --with-pydebug  
make -s -j4
```

**Ao invés de seguir as instruções do passo 5 contido no link acima**, chame por:
```
$ sudo make install
```

A diferença é que neste caso **não** estamos removendo o Python 2 nativo do sistema, ambas versões serão mantidas. Desta forma o Python 3 já vira com o _pip_. 

(a versão do tutorial não possui o pip)
