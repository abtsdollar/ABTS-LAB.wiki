공식 RPC API 인터페이스 외에도 go-symverse는 bootnode에 대한 추가 관리 API를 지원합니다. 공식 API와 마찬가지로 JSON-RPC를 사용하여 제공되며 정확히 동일한 규칙을 따릅니다.

관리 API 활성화
Bootnode RPC 끝점을 통해 이러한 API를 제공하려면 --${interface}api 명령 줄 인수 를 사용하여 API를 지정하십시오 (여기서는 WebSocket 끝점의 경우 HTTP 끝 점일 ${interface}수 있음) .rpcws

예를 들면 : bootnode --rpcapi "bootnode" --rpc

HTTP 인터페이스를 통해 공식 부트 노드 API를 활성화합니다.
HTTP RPC 인터페이스는 --rpc플래그를 사용하여 명시 적으로 활성화해야합니다 .

HTTP ( rpc) 또는 WebSocket ( ws) 인터페이스를 통해 API를 제공하면이 인터페이스 (DApp, 브라우저 탭 등)에 액세스 할 수있는 모든 사용자에게 API에 대한 액세스 권한이 부여됩니다. 활성화하는 API에주의하십시오.

인터페이스가 제공하는 API를 확인하기 위해 modulesJSON-RPC 메서드를 호출 할 수 있습니다.

관리 API 목록
공식적으로 공개 된 공식 RPC API 네임 스페이스 외에도 Bootnode는 다음과 같은 추가 관리 API 네임 스페이스를 제공합니다.

bootnode: bootnodenode 관리
부트 노드
getNodes
getCloseNodes
부트 노드
adminAPI를 사용하면 포함하지만 네트워크 피어와 RPC 엔드 포인트 관리에 국한되지, 당신의 bootnode 인스턴스를 통해 세밀하게 제어 할 수 있도록 몇 가지 표준이 아닌 RPC의 방법에 액세스 할 수 있습니다.

bootnode_getNodes
이 getNodes메서드는 네트워크에 살아있는 노드 정보를 요청합니다. 부트 노드는 항상 이러한 노드에 대한 연결을 유지하려고 시도하며 원격 연결이 중단되면 가끔씩 다시 연결합니다.

고객	메서드 호출
가다	bootnode.GetNodes() ([]NodesData, error)
RPC	{ "jsonrpc": "2.0", "method": "bootnode_getNodes", "id": 1}
예
>  curl  - X  POST  - H  "Content-Type : application / json; charset = utf-8"  - 데이터  '{ "jsonrpc": "2.0", "method": "bootnode_getNodes", "id": 1}'http : //127.0.0.1:8547

{ 
    "jsonrpc" : "2.0" , 
    "id" : 0 , 
    "result" : [ 
        { 
            "id" : 1 , 
            "rpcaddress" : "127.0.0.1" , 
            "rpcport" : "8007" , 
            "enodeId" : " ecbd7d1e3b7636f2463f987c810a8ea9f3df3da45a94e5ebd1588b27c302498edb57899e19f046d671b2ff8061b3c819312b2be10a14f9f1994083874e82994f " 
        } , 
        { 
            "id " : 2 , 
            "rpcaddress " : 2 , "rpcaddress ", 
            "rpcport" : "8004" ,
            "enodeId" : "f80a50d360dfb6ac886d268ec51584a0c9c6fdde9a016a10cd2b1bd06663647bdf6ce7e35f36bb98f45201890077999da91b1164a813281992443031040feed6" 
        } , 
        { 
            "ID" : 3 , 
            "rpcaddress" : "127.0.0.1" , 
            "rpcport" : "8002" , 
            "enodeId" : "6db63b7a017abec62dbe3e51b6185ee023d7f06dba0b66a4b62b8db5f819938ecc02b5006c4943b1e5e8dab5bf329f255665eb2c0235cf0bfed99c69a28a93a5" 
        } , 
        { 
            "ID" : 4 , 
            "rpcaddress" : "127.0.0.1", 
            "rpcport" : "8006" ,
            "enodeId" : "9afc947fb6491c7bdad572c0036e6b7bad5ffa98cfff0b5c8078c16cf10c51dd252cd6fc56931e13dd5e1a0c0a11cf8970132269a518c1db1bf1395cc21dac87" 
        } , 
        { 
            "ID" : 5 , 
            "rpcaddress" : "127.0.0.1" , 
            "rpcport" : "8001" , 
            "enodeId" : "17b2c3851a8008b879f7b9d2dd8c2a9412b3ee28bc10dc6c152baf8c9ffc6a37c20932f9a94e4fb8b216d9ed32d71e1d77a82b3eb82ade50a2b10eb641d51761" 
        } , 
        { 
            "ID" : 6 , 
            "rpcaddress" : "127.0.0.1", 
            "rpcport" : "8003" ,
            "enodeId" : "95914f59f6545970381795dc026ae4d3b0e8307aab2739ca089bdd2663809aac80dd0cf6b1ffbcf8cf7e27983846714daa55c931fb20e513a1ad9f0968332a3f" 
        } , 
        { 
            "ID" : 7 , 
            "rpcaddress" : "127.0.0.1" , 
            "rpcport" : "8005" , 
            "enodeId" : "4a2eaedd3ca6d36c66c23e431c3a32be436dc8727bbff5668577032e7f4ca85e3b0fa57b8916de9548243a2b89975d4d94a91dd5d658ccae5f1daea443c7c6e7" 
        } 
    ] 
}
bootnode_getCloseNodes
이 getCloseNodes메서드는 지정된 IP 정보에서 지리적으로 가까운 노드 정보를 요청합니다.

고객	메서드 호출
가다	bootnode.GetCloseNodes(ip string) ([]NodesData, error)
RPC	{ "jsonrpc": "2.0", "method": "bootnode_getCloseNodes", "params": [문자열], "id": 1}
예
>  curl  - X  POST  - H  "Content-Type : application / json; charset = utf-8"  - 데이터  '{ "jsonrpc": "2.0", "method": "bootnode_getCloseNodes", "params": [ "112.51 .172.160 "],"id ": 1} 'http : //127.0.0.1:8547

{ 
    "jsonrpc" : "2.0" , 
    "id" : 1 , 
    "result" : [ 
        { 
            "id" : 7 , 
            "rpcaddress" : "127.0.0.1" , 
            "rpcport" : "8003" , 
            "enodeId" : " 95914f59f6545970381795dc026ae4d3b0e8307aab2739ca089bdd2663809aac80dd0cf6b1ffbcf8cf7e27983846714daa55c931fb20e513a1ad9f0968332a3f " 
        } , 
        { 
            "id " : 6 , 
            "rpcaddress " : "127.0.0.1, 
            "rpcport" : "8006" ,
            "enodeId" : "9afc947fb6491c7bdad572c0036e6b7bad5ffa98cfff0b5c8078c16cf10c51dd252cd6fc56931e13dd5e1a0c0a11cf8970132269a518c1db1bf1395cc21dac87" 
        } , 
        { 
            "ID" : 5 , 
            "rpcaddress" : "127.0.0.1" , 
            "rpcport" : "8005" , 
            "enodeId" : "4a2eaedd3ca6d36c66c23e431c3a32be436dc8727bbff5668577032e7f4ca85e3b0fa57b8916de9548243a2b89975d4d94a91dd5d658ccae5f1daea443c7c6e7" 
        } 
    ] 
}