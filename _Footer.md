Use the method:
    
    NSString *resourcePath = @"resourcecollectionname";
    
    
    [[DataController shared]VKS_readRequest_For:resourcePath _After:^(NSArray *entities) {
        
        
        if ([entities count]>0)
        {
            NSArray *ArticleIds =[[[entities valueForKey:@"properties"]valueForKey:@"GetCurrentDateTimeSet"]valueForKey:@"value"];
            ;
            [[[UIAlertView alloc]initWithTitle:@"Success" message:[ArticleIds componentsJoinedByString:@"+"] delegate:nil cancelButtonTitle:@"Ok" otherButtonTitles: nil]show];
            
        }
        
        
        NSLog(@"Entities Description: %@",[entities description]);
        
    }];