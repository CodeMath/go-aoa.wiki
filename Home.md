## Welcome to the go-aoa wiki!

### AOA Console Command

> first you access the AOA javascript console. and must active own delegate!

So, try this 

```
personal.activateDelegate(aoa.accounts[0], ‘’)
```

### 1. aoa.
```
{
  accounts: ["AOAa5e05789ebdac46a027e3a8566accbff50282f54", "AOA97a489440d022c40364216dfc45dcd7ddbf6f3bb"],
  blockNumber: 0,
  compile: {
    lll: function(),
    serpent: function(),
    solidity: function()
  },
  defaultAccount: undefined,
  defaultBlock: "latest",
  gasPrice: 4000000000,
  pendingTransactions: [],
  protocolVersion: "0x15",
  syncing: false,
  call: function(),
  contract: function(abi),
  estimateGas: function(),
  filter: function(options, callback, filterCreationErrorCallback),
  getAbi: function(),
  getAccounts: function(callback),
  getAssetBalance: function(),
  getAssetInfo: function(),
  getBalance: function(),
  getBlock: function(),
  getBlockNumber: function(callback),
  getBlockTransactionCount: function(),
  getCode: function(),
  getCompilers: function(),
  getDelegate: function(),
  getDelegateList: function(),
  getDetailBalance: function(),
  getGasPrice: function(callback),
  getPendingTransactions: function(callback),
  getProtocolVersion: function(callback),
  getRawTransaction: function(),
  getRawTransactionFromBlock: function(),
  getStorageAt: function(),
  getSyncing: function(callback),
  getTopDelegateList: function(),
  getTransaction: function(),
  getTransactionCount: function(),
  getTransactionCountIncludePending: function(),
  getTransactionFromBlock: function(),
  getTransactionReceipt: function(),
  getVotesList: function(),
  getVotesNumber: function(),
  isSyncing: function(callback),
  resend: function(),
  sendRawTransaction: function(),
  sendTransaction: function(),
  sign: function(),
  signTransaction: function(),
  submitTransaction: function()
}
```

### 2. personal.
```
{
  listAccounts: ["AOAa5e05789ebdac46a027e3a8566accbff50282f54", "AOA97a489440d022c40364216dfc45dcd7ddbf6f3bb"],
  listWallets: [{
      accounts: [{...}],
      status: "Unlocked",
      url: "keystore:///data/aoa/aoa-data/keystore/UTC--2018-11-28T07-05-00.305018000Z--a5e05789ebdac46a027e3a8566accbff50282f54"
  }, {
      accounts: [{...}],
      status: "Locked",
      url: "keystore:///data/aoa/aoa-data/keystore/UTC--2018-11-28T07-25-47.448614000Z--97a489440d022c40364216dfc45dcd7ddbf6f3bb"
  }],
  activateDelegate: function(),
  deriveAccount: function(),
  ecRecover: function(),
  getListAccounts: function(callback),
  getListWallets: function(callback),
  importRawKey: function(),
  lockAccount: function(),
  newAccount: function github.com/ABitchain/go-ABitchain/console.(*bridge).NewAccount-fm(),
  openWallet: function github.com/ABitchain/go-ABitchain/console.(*bridge).OpenWallet-fm(),
  sendTransaction: function(),
  sign: function github.com/ABitchain/go-ABitchain/console.(*bridge).Sign-fm(),
  signTransaction: function(),
  unlockAccount: function github.com/ABitchain/go-ABitchain/console.(*bridge).UnlockAccount-fm()
}

```

### 3. admin.
```
{
  datadir: "/data/aoa/aoa-data",
  nodeInfo: {
    enode: "enode://7fe33dbc2a2740b475e3eae5b4380d5f63fb787b6b4df2a6b95e5bef20438a731545aec148b5133eb565a24f7a955b432664718f346dbcd5aadd97279fc35313@[::]:59004?discport=0",
    id: "7fe33dbc2a2740b475e3eae5b4380d5f63fb787b6b4df2a6b95e5bef20438a731545aec148b5133eb565a24f7a955b432664718f346dbcd5aadd97279fc35313",
    ip: "::",
    listenAddr: "[::]:59004",
    name: "Aurora/v1.1.16-unstable-adde669a/darwin-amd64/go1.9.4",
    ports: {
      discovery: 0,
      listener: 59004
    },
    protocols: {
      aoa: {
        config: {...},
        genesis: "0x1793497de9cdf249aad13067801328d9efec947677c9d427003122c7aa53e881",
        head: "0x1793497de9cdf249aad13067801328d9efec947677c9d427003122c7aa53e881",
        network: 1
      }
    }
  },
  peers: [],
  addPeer: function(),
  clearHistory: function(),
  exportChain: function(),
  getDatadir: function(callback),
  getNodeInfo: function(callback),
  getPeers: function(callback),
  importChain: function(),
  openTopNet: function(),
  removePeer: function(),
  sleep: function github.com/ABitchain/go-ABitchain/console.(*bridge).Sleep-fm(),
  sleepBlocks: function github.com/ABitchain/go-ABitchain/console.(*bridge).SleepBlocks-fm(),
  startRPC: function(),
  startWS: function(),
  stopRPC: function(),
  stopWS: function()
}
```

### 4. debug.
```
{
  backtraceAt: function(),
  blockProfile: function(),
  chaindbCompact: function(),
  chaindbProperty: function(),
  cpuProfile: function(),
  dumpBlock: function(),
  freeOSMemory: function(),
  gcStats: function(),
  getBadBlocks: function(),
  getBlockRlp: function(),
  getModifiedAccountsByHash: function(),
  getModifiedAccountsByNumber: function(),
  getTranTypeNum: function(),
  goTrace: function(),
  memStats: function(),
  metrics: function(),
  preimage: function(),
  printBlock: function(),
  seedHash: function(),
  setBlockProfileRate: function(),
  setGCPercent: function(),
  setHead: function(),
  stacks: function(),
  startCPUProfile: function(),
  startGoTrace: function(),
  stopCPUProfile: function(),
  stopGoTrace: function(),
  storageRangeAt: function(),
  traceBlock: function(),
  traceBlockByHash: function(),
  traceBlockByNumber: function(),
  traceBlockFromFile: function(),
  traceTransaction: function(),
  verbosity: function(),
  vmodule: function(),
  writeBlockProfile: function(),
  writeMemProfile: function()
}
```

### 5. net.
```
{
  listening: true,
  peerCount: {
    commonNet: 0,
    topNet: 0
  },
  version: "1",
  getListening: function(callback),
  getPeerCount: function(callback),
  getVersion: function(callback)
}

```

### 6. txpool.
```
  content: {
    pending: {},
    queued: {}
  },
  inspect: {
    pending: {},
    queued: {}
  },
  status: {
    pending: 0,
    queued: 0
  },
  getContent: function(callback),
  getInspect: function(callback),
  getStatus: function(callback)
}
```

### 7. rpc.
```
{
  modules: {
    admin: "1.0",
    aoa: "1.0",
    debug: "1.0",
    net: "1.0",
    personal: "1.0",
    rpc: "1.0",
    txpool: "1.0",
    web3: "1.0"
  },
  getModules: function(callback)
}
```

### 8. web3.
```
{
  admin: {
    datadir: "/data/aoa/aoa-data",
    nodeInfo: {
      enode: "enode://7fe33dbc2a2740b475e3eae5b4380d5f63fb787b6b4df2a6b95e5bef20438a731545aec148b5133eb565a24f7a955b432664718f346dbcd5aadd97279fc35313@[::]:59004?discport=0",
      id: "7fe33dbc2a2740b475e3eae5b4380d5f63fb787b6b4df2a6b95e5bef20438a731545aec148b5133eb565a24f7a955b432664718f346dbcd5aadd97279fc35313",
      ip: "::",
      listenAddr: "[::]:59004",
      name: "Aurora/v1.1.16-unstable-adde669a/darwin-amd64/go1.9.4",
      ports: {
        discovery: 0,
        listener: 59004
      },
      protocols: {
        aoa: {...}
      }
    },
    peers: [],
    addPeer: function(),
    clearHistory: function(),
    exportChain: function(),
    getDatadir: function(callback),
    getNodeInfo: function(callback),
    getPeers: function(callback),
    importChain: function(),
    openTopNet: function(),
    removePeer: function(),
    sleep: function github.com/ABitchain/go-ABitchain/console.(*bridge).Sleep-fm(),
    sleepBlocks: function github.com/ABitchain/go-ABitchain/console.(*bridge).SleepBlocks-fm(),
    startRPC: function(),
    startWS: function(),
    stopRPC: function(),
    stopWS: function()
  },
  aoa: {
    accounts: ["AOAa5e05789ebdac46a027e3a8566accbff50282f54", "AOA97a489440d022c40364216dfc45dcd7ddbf6f3bb"],
    blockNumber: 0,
    compile: {
      lll: function(),
      serpent: function(),
      solidity: function()
    },
    defaultAccount: undefined,
    defaultBlock: "latest",
    gasPrice: 4000000000,
    pendingTransactions: [],
    protocolVersion: "0x15",
    syncing: false,
    call: function(),
    contract: function(abi),
    estimateGas: function(),
    filter: function(options, callback, filterCreationErrorCallback),
    getAbi: function(),
    getAccounts: function(callback),
    getAssetBalance: function(),
    getAssetInfo: function(),
    getBalance: function(),
    getBlock: function(),
    getBlockNumber: function(callback),
    getBlockTransactionCount: function(),
    getCode: function(),
    getCompilers: function(),
    getDelegate: function(),
    getDelegateList: function(),
    getDetailBalance: function(),
    getGasPrice: function(callback),
    getPendingTransactions: function(callback),
    getProtocolVersion: function(callback),
    getRawTransaction: function(),
    getRawTransactionFromBlock: function(),
    getStorageAt: function(),
    getSyncing: function(callback),
    getTopDelegateList: function(),
    getTransaction: function(),
    getTransactionCount: function(),
    getTransactionCountIncludePending: function(),
    getTransactionFromBlock: function(),
    getTransactionReceipt: function(),
    getVotesList: function(),
    getVotesNumber: function(),
    isSyncing: function(callback),
    resend: function(),
    sendRawTransaction: function(),
    sendTransaction: function(),
    sign: function(),
    signTransaction: function(),
    submitTransaction: function()
  },
  bzz: {
    hive: undefined,
    info: undefined,
    blockNetworkRead: function(),
    download: function(),
    get: function(),
    getHive: function(callback),
    getInfo: function(callback),
    modify: function(),
    put: function(),
    retrieve: function(),
    store: function(),
    swapEnabled: function(),
    syncEnabled: function(),
    upload: function()
  },
  currentProvider: {
    newAccount: function(),
    openWallet: function(),
    send: function github.com/ABitchain/go-ABitchain/console.(*bridge).Send-fm(),
    sendAsync: function github.com/ABitchain/go-ABitchain/console.(*bridge).Send-fm(),
    sign: function(),
    unlockAccount: function()
  },
  db: {
    getHex: function(),
    getString: function(),
    putHex: function(),
    putString: function()
  },
  debug: {
    backtraceAt: function(),
    blockProfile: function(),
    chaindbCompact: function(),
    chaindbProperty: function(),
    cpuProfile: function(),
    dumpBlock: function(),
    freeOSMemory: function(),
    gcStats: function(),
    getBadBlocks: function(),
    getBlockRlp: function(),
    getModifiedAccountsByHash: function(),
    getModifiedAccountsByNumber: function(),
    getTranTypeNum: function(),
    goTrace: function(),
    memStats: function(),
    metrics: function(),
    preimage: function(),
    printBlock: function(),
    seedHash: function(),
    setBlockProfileRate: function(),
    setGCPercent: function(),
    setHead: function(),
    stacks: function(),
    startCPUProfile: function(),
    startGoTrace: function(),
    stopCPUProfile: function(),
    stopGoTrace: function(),
    storageRangeAt: function(),
    traceBlock: function(),
    traceBlockByHash: function(),
    traceBlockByNumber: function(),
    traceBlockFromFile: function(),
    traceTransaction: function(),
    verbosity: function(),
    vmodule: function(),
    writeBlockProfile: function(),
    writeMemProfile: function()
  },
  isIBAN: undefined,
  net: {
    listening: true,
    peerCount: {
      commonNet: 0,
      topNet: 0
    },
    version: "1",
    getListening: function(callback),
    getPeerCount: function(callback),
    getVersion: function(callback)
  },
  personal: {
    listAccounts: ["AOAa5e05789ebdac46a027e3a8566accbff50282f54", "AOA97a489440d022c40364216dfc45dcd7ddbf6f3bb"],
    listWallets: [{
        accounts: [...],
        status: "Unlocked",
        url: "keystore:///data/aoa/aoa-data/keystore/UTC--2018-11-28T07-05-00.305018000Z--a5e05789ebdac46a027e3a8566accbff50282f54"
    }, {
        accounts: [...],
        status: "Locked",
        url: "keystore:///data/aoa/aoa-data/keystore/UTC--2018-11-28T07-25-47.448614000Z--97a489440d022c40364216dfc45dcd7ddbf6f3bb"
    }],
    activateDelegate: function(),
    deriveAccount: function(),
    ecRecover: function(),
    getListAccounts: function(callback),
    getListWallets: function(callback),
    importRawKey: function(),
    lockAccount: function(),
    newAccount: function github.com/ABitchain/go-ABitchain/console.(*bridge).NewAccount-fm(),
    openWallet: function github.com/ABitchain/go-ABitchain/console.(*bridge).OpenWallet-fm(),
    sendTransaction: function(),
    sign: function github.com/ABitchain/go-ABitchain/console.(*bridge).Sign-fm(),
    signTransaction: function(),
    unlockAccount: function github.com/ABitchain/go-ABitchain/console.(*bridge).UnlockAccount-fm()
  },
  providers: {
    HttpProvider: function(host, timeout, user, password),
    IpcProvider: function(path, net)
  },
  rpc: {
    modules: {
      admin: "1.0",
      aoa: "1.0",
      debug: "1.0",
      net: "1.0",
      personal: "1.0",
      rpc: "1.0",
      txpool: "1.0",
      web3: "1.0"
    },
    getModules: function(callback)
  },
  settings: {
    defaultAccount: undefined,
    defaultBlock: "latest"
  },
  shh: {
    addPrivateKey: function(),
    addSymKey: function(),
    deleteKeyPair: function(),
    deleteSymKey: function(),
    generateSymKeyFromPassword: function(),
    getPrivateKey: function(),
    getPublicKey: function(),
    getSymKey: function(),
    hasKeyPair: function(),
    hasSymKey: function(),
    info: function(),
    markTrustedPeer: function(),
    newKeyPair: function(),
    newMessageFilter: function(options, callback, filterCreationErrorCallback),
    newSymKey: function(),
    post: function(),
    setMaxMessageSize: function(),
    setMinPoW: function(),
    version: function()
  },
  txpool: {
    content: {
      pending: {},
      queued: {}
    },
    inspect: {
      pending: {},
      queued: {}
    },
    status: {
      pending: 0,
      queued: 0
    },
    getContent: function(callback),
    getInspect: function(callback),
    getStatus: function(callback)
  },
  version: {
    aoaeum: "0x15",
    api: "0.20.1",
    network: "1",
    node: "Aurora/v1.1.16-unstable-adde669a/darwin-amd64/go1.9.4",
    whisper: undefined,
    getAoaeum: function(callback),
    getNetwork: function(callback),
    getNode: function(callback),
    getWhisper: function(callback)
  },
  BigNumber: function a(e,n),
  createBatch: function(),
  fromAscii: function(str),
  fromDecimal: function(value),
  fromICAP: function(icap),
  fromUtf8: function(str),
  fromWei: function(number, unit),
  isAddress: function(address),
  isChecksumAddress: function(address),
  isConnected: function(),
  padLeft: function(string, chars, sign),
  padRight: function(string, chars, sign),
  reset: function(keepIsSyncing),
  setProvider: function(provider),
  sha3: function(string, options),
  toAscii: function(hex),
  toBigNumber: function(number),
  toChecksumAddress: function(address),
  toDecimal: function(value),
  toHex: function(val),
  toUtf8: function(hex),
  toWei: function(number, unit)
}
```