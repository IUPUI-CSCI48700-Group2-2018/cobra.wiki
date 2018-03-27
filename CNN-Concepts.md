Resources For AI:

CNN Concepts:
- Some CNN Roots: http://yann.lecun.com/exdb/publis/pdf/lecun-89.pdf (Sections 3.3-3.7 especially good)
- Deep Learning Overview:  http://eds.a.ebscohost.com/eds/detail/detail?vid=5&sid=d8aebc6b-e6ae-4559-98d4-628ace96ae96%40sessionmgr4009&bdata=JnNpdGU9ZWRzLWxpdmU%3d#AN=edsgcl.415563174&db=edsgih (Just click “PDF Full Text”, focus on page 4)
- An Architecture: http://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks.pdf 
    - “At test time, we use all the neurons but multiply their outputs by 0.5, which is a reasonable approximation to taking the geometric mean of the predictive distributions produced by the exponentially-many dropout networks”
    - “Dropout roughly doubles the number of iterations required to converge.”
    - Smaller Dataset == Smaller Network?
    - Enlarge dataset by extracting random NxN squares from images, translating, reflecting, etc. This reduces overfitting a lot
- Dropout layer: https://arxiv.org/pdf/1207.0580.pdf
    - “Instead of penalizing the squared length (L2 norm) of the whole weight vector, we set an upper bound on the L2 norm of the incoming weight vector for each individual hidden unit. If a weight-update violates this constraint, we renormalize the weights of the hidden unit by division. Using a constraint rather than a penalty prevents weights from growing very large no matter how large the proposed weight-update is. This makes it possible to start with a very large learning rate which decays during learning, thus allowing a far more thorough search of the weight-space than methods that start with small weights and use a small learning rate”	
- Stochastic Pooling: https://arxiv.org/pdf/1301.3557.pdf
