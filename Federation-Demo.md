```javascript
const tfjsModelBuilder = await import("https://episphere.github.io/tfjs/modelBuilder.js") 
const m = new tfjsModelBuilder.TFJSModel({})
await m.loadData({
    'datasetURL': "https://episphere.github.io/ai/data/irisOHE.json",
    "labelFieldName": "species",
    "trainTestRatio": 0.8
})
 
document.addEventListener("webFed_newPeer", (event)=>{
    const delta = event.detail
    const newPeerOperations = delta.filter(operation => {
        return operation.hasOwnProperty("insert")
    })
    if (newPeerOperations.length > 0) {
        const newPeerNames = newPeerOperations.map(operation => {
            const insertOperations = operation.insert.filter(insertOp => insertOp.hasOwnProperty("name") && insertOp.hasOwnProperty("_webRTCPeerId"))
            return insertOperations.map(op => op.name)
        }).flat()
        newPeerNames.forEach(newPeer => {
            console.log(`New Peer ${newPeer} joined.`)
        })
    }
})
const webFed = await import("https://episphere.github.io/lab/webFed_yjs.js")
const fed = new webFed.WebFed({
    'signalingServer': "https://signalyjs-df59a68bd6e6.herokuapp.com",
    'selfName': "Jonas",
    'federationName': "federation_x",
    'dataset': m.dataset
})
document.addEventListener("webFed_synced", (event) =>{
    if (event.detail.synced) {
        const allPeers = fed.getAllPeers()
        allPeers.forEach(peer => {
            if (!peer.isSelf)
                console.log(`Connected to peer ${peer.name}`)
        })
    }
})
```