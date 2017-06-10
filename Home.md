Welcome to the Tetlis_swift wiki!


## 今週の変更する点 (2017/06/10)
これで画面遷移で音も消えるはず。
Spritekitに SKAudioNode ってのが追加されてた
- [[Swift] SpriteKit. SKAudioNode リスナーとの距離や速度で音が変化する | はじはじアプリ体験記](http://hajihaji-lemon.com/smartphone/swift/spritekit-skaudionode/)


```swift:BoardScene.swift

class BoardScene: SKScene, SKPhysicsContactDelegate{

    override func didMove(to view: SKView) {
        //>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
        var bgmSoundAction = SKAudioNode(fileNamed: "BGM179-161031-bokobokobomber-wav.wav")
        bgmSoundAction.autoplayLooped = true
        self.addChild(bgmSoundAction)
        //<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<
    }

    func finish(){
        //>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
        removeAllChildren()
        removeAllActions()
        timer?.invalidate()
        //<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<
    }

}



```