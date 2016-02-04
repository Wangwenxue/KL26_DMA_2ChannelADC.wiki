DMA_DCRn 的 LINKCC 位
Allows DMA channels to have their transfers linked. The current DMA channel triggers a DMA request to
the linked channels (LCH1 or LCH2) depending on the condition described by the LINKCC bits.

00-	No channel-to-channel linking

01-	Perform a link to channel LCH1 after each cycle-steal transfer followed by a link to LCH2 after the
BCR decrements to 0.
        每个Cycle-steal之后，触发LCH1，当BCR减小为0时，触发LCH2

10-	Perform a link to channel LCH1 after each cycle-steal transfer
        每个Cycle-steal之后，触发LCH1

11-	Perform a link to channel LCH1 after the BCR decrements to 0.
        当前的DMA当BCR减小到0时，触发LCH1 
