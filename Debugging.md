If a test suddenly fails without having changed anything, consider that the Garbage Collector might have not worked properly. 
Moreover the Algernon cache is currently only build once and never updated, therefore it might be helpful to clear the cache once in a while .

'''
Algernon allInstancesDo: [algernon | algernon delete].
ALGCache allInstancesDo: [:c | c clear].
ALGItemProvider initializeItems.
'''
