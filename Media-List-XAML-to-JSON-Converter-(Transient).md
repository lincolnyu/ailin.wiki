  

The following is the code used to pick up media list XAML elements from the previous version of MainWindow.xaml and convert them to corresponding JSON data representation with some manual correction afterwards. Can check out such a XAML file from 7dc6e8e8b26c9116799f946958fb30c706092385

    using System;
    using System.IO;
    using System.Text;
    using System.Collections.Generic;
    using System.Linq;

    namespace xamlToJsonConverter
    {
        class Program
        {
            static int IndexOfEnd(string src, string query, int start = 0)
            {
                var i = src.IndexOf(query, start);
                if (i < 0) return -1;
                return i + query.Length;
            }
            
            // returns a tuple of ( position after the closing, text in the textblock, style if any, margin if any, hyperlink if any)
            static Tuple<int, string, string, string, string> GetNextText(string s, int start = 0)
            {
                const string titleHead = "<TextBlock";
                const string titleTail = "</TextBlock>";
                var titleHeadStart = s.IndexOf(titleHead, start);
                if (titleHeadStart < 0) return null;
                string style = null;
                var styleStart = IndexOfEnd(s, "Style=\"", titleHeadStart + titleHead.Length);
                if (styleStart >= 0)
                {
                    var styleEnd = s.IndexOf("\"", styleStart);
                    if (styleEnd >= 0)
                    {
                        style = s.Substring(styleStart, styleEnd-styleStart);
                    }
                }
                string margin = null;
                var marginStart = IndexOfEnd(s, "Margin=\"", titleHeadStart + titleHead.Length);
                if (marginStart >= 0)
                {
                    var marginEnd  = s.IndexOf("\"", marginStart);
                    if (marginEnd >= 0)
                    {
                        margin = s.Substring(marginStart, marginEnd-marginStart);
                    } 
                }

                var titleStart = IndexOfEnd(s, ">", titleHeadStart + titleHead.Length);
                var titleEnd = s.IndexOf(titleTail, titleStart);
                var title = s.Substring(titleStart, titleEnd-titleStart).Trim();
                string uri = null;
                if (title.StartsWith("<Hyperlink"))
                {
                    var realTitleStart = title.IndexOf(">");
                    if (realTitleStart >= 0)
                    {
                        realTitleStart += 1;
                        var realTitleEnd = title.IndexOf("<", realTitleStart);
                        if (realTitleEnd >= 0) 
                        {
                            var uriStart = IndexOfEnd(title, "NavigateUri=\"");
                            if (uriStart >= 0)
                            {
                                var uriEnd = title.IndexOf("\"", uriStart);
                                if (uriEnd >= 0)
                                {
                                    uri = title.Substring(uriStart, uriEnd-uriStart);
                                }
                            }
                            title = title.Substring(realTitleStart, realTitleEnd - realTitleStart).Trim();
                        }
                    } 
                }
                return new Tuple<int, string, string, string, string>(
                    titleEnd + titleTail.Length, title, style, margin, uri);
            }

            static IEnumerable<Tuple<bool, string, string>> GetAllTracks(string wrapInner)
            {
                var p = 0;
                for (var i = 0;; i++)
                {
                    var witt = GetNextText(wrapInner, p);
                    if (witt == null) break;
                    var margin = witt.Item4;
                    var ttitle = witt.Item2.Trim();
                    var isHead = ttitle.EndsWith(":") || i == 0 || margin?.StartsWith("10") == true;
                    yield return new Tuple<bool, string, string>(isHead, ttitle, witt.Item5);
                    p = witt.Item1;
                }
            }

            private static string ProcesMissing(List<string> missingList)
            {
                var missing = missingList.FirstOrDefault(x=>!x.Contains("告知作者"));
                if (missing == null)
                {
                    missing = missingList.First();
                }
                if (!missing.Contains("告知作者"))
                {
                    return missing.Replace("\"", "\\\"");
                }
                if (missing.Contains("资源暂无"))
                {
                    return "true";
                }
                var sb = new StringBuilder();
                var hyperHeadStart = missing.IndexOf("<Hyperlink");
                if (hyperHeadStart >= 0)
                {
                    sb.Append(missing.Substring(0, hyperHeadStart));

                    var hyperHeadEnd = IndexOfEnd(missing, ">", hyperHeadStart + "<Hyperlink".Length);
                    //var hyperHead = missing.Substring(hyperHeadStart, hyperHeadEnd-hyperHeadStart);
                    //var uriStart = IndexOfEnd(hyperHead, "NavigateUri=\""); 
                    //var uriEnd = hyperHead.IndexOf("\"", uriStart);
                    //var uri = hyperHead.Substring(uriStart, uriEnd-uriStart);

                    var hyperTailStart = missing.IndexOf("</Hyperlink>", hyperHeadEnd);
                    if (hyperTailStart >= 0)
                    {
                        sb.Append(missing.Substring(hyperHeadEnd, hyperTailStart-hyperHeadEnd));
                        sb.Append(missing.Substring(hyperTailStart + "</Hyperlink>".Length));
                    }
                    else
                    {
                        sb.Append(missing.Substring(hyperHeadEnd));
                    }
                }
                return sb.ToString();
            }

            private static Tuple<string, string> ParseDateAndType(string subt)
            {
                var endYr = subt.IndexOf("年");
                if (endYr >= 0)
                {
                    var yr = subt.Substring(0, endYr);
                    var typeStr = subt.Substring(endYr+"年".Length);
                    string type = null;
                    switch (typeStr)
                    {
                        case "电影":
                            type = "film";
                            break;
                        case "微电影":
                            type = "short";
                            break;
                        case "电视剧":
                            type = "tv";
                            break;
                        default:
                            return null;
                    }
                    return new Tuple<string, string>(yr, type);
                }
                return null;
            }

            private static Tuple<string, string> SplitTitle(string rawTitle)
            {
                if(rawTitle.StartsWith("西游记"))
                {
                    return new Tuple<string, string>("西游记之趣经女儿国", "1986年电视剧");
                }

                var mainTitleEnd = rawTitle.LastIndexOf("（");
                var title = mainTitleEnd >= 0? rawTitle.Substring(0, mainTitleEnd) : rawTitle;
                // TODO category and date ...
                var subtStart = mainTitleEnd + "（".Length;
                var subtEnd = rawTitle.IndexOf("）", subtStart);
                var subt = rawTitle.Substring(subtStart, subtEnd-subtStart);
                return new Tuple<string, string>(title, subt);

            }

            static string Process(string xaml)
            {
                var sb = new StringBuilder();
                sb.AppendLine("{");
                sb.AppendLine("  \"version\": \"1.0\",");
                sb.AppendLine("  \"mediaList\": [");
                const string titleStyle = "{StaticResource ResourceKey=VideoTitle}";
                var p = 0;
                var pNext = 0;
                var notFirst = false;
                var id = 1;
                for (;; p = pNext)
                {
                    p = IndexOfEnd(xaml, "<ListBoxItem", p);
                    if (p < 0) break;
                    var subStart = IndexOfEnd(xaml, ">", p);
                    var subEnd = xaml.IndexOf("</ListBoxItem", subStart);
                    if (subEnd < 0) 
                    {
                        subEnd = pNext = xaml.Length;
                    } 
                    else
                    {
                        pNext = subEnd + "</ListBoxItem".Length;
                    }
                    var sub = xaml.Substring(subStart, subEnd-subStart);

                    var ttuple = GetNextText(sub);
                    Tuple<string, string> subtt = null;
                    if (ttuple != null && ttuple.Item3 == titleStyle)
                    {
                        var rawTitle = ttuple.Item2;
                        var uri = ttuple.Item5;
                        var titleTailEnd = ttuple.Item1;

                        var split = SplitTitle(rawTitle);
                        var title = split.Item1;
                        var subt = split.Item2;

                        subtt = ParseDateAndType(subt);

                        var wrapStart = IndexOfEnd(sub, "<WrapPanel", titleTailEnd);
                        IEnumerable<Tuple<bool, string, string>> tracks = null;
                        if (wrapStart >= 0)
                        {
                            var wrapInnerStart = IndexOfEnd(sub, ">", wrapStart);
                            var wrapInnerEnd = sub.IndexOf("</WrapPanel");
                            var wrapInner = sub.Substring(wrapInnerStart, wrapInnerEnd-wrapInnerStart);

                            tracks = GetAllTracks(wrapInner);
                        }
                        
                        if (notFirst)
                        {
                            sb.AppendLine(",");
                        }
                        else
                        {
                            notFirst = true;
                        }

                        sb.AppendLine("    {");
                        sb.AppendLine($"      \"id\": \"asset{id++}\",");
                        sb.Append($"      \"title\": \"{title}\"");
                        if (uri != null)
                        {
                            sb.AppendLine(",");
                            sb.Append($"      \"link\": \"{uri}\"");
                        }
                        if (subtt != null)
                        {
                            sb.AppendLine(",");
                            sb.AppendLine($"      \"date\": \"{subtt.Item1}\",");
                            sb.Append($"      \"type\": \"{subtt.Item2}\"");
                        }
                        var missing = new List<string>();
                        if (tracks != null)
                        {
                            var notFirst2 = false;
                            var lastWasHead = false;
                            var tlist = tracks.ToList();
                            for  (var it = 0; it < tlist.Count; it++)
                            {
                                var t = tlist[it];
                                if (t.Item2 == "..." && string.IsNullOrWhiteSpace(t.Item3))
                                {
                                    continue;
                                }
                                if (t.Item2.Contains("告知作者") || t.Item2.Contains("尚未公映"))
                                {
                                    missing.Add(t.Item2);
                                    continue;
                                }
                                if (!notFirst2)
                                {
                                    sb.AppendLine(",");
                                    sb.AppendLine("      \"sources\": [");
                                }
                                var isHead = t.Item1;
                                if (isHead)
                                {
                                    var tname = t.Item2;
                                    if (it < tlist.Count - 1 && tlist[it+1].Item2 == "：")
                                    {
                                        tname += "：";
                                        it++;
                                    }
                                    if (notFirst2)
                                    {
                                        sb.AppendLine();
                                        if (!lastWasHead)
                                        {
                                            sb.AppendLine("          ]");
                                        }
                                        sb.AppendLine("        },");
                                    }
                                    sb.AppendLine("        {");
                                    sb.Append($"          \"name\": \"{tname}\"");
                                    if (!string.IsNullOrWhiteSpace(t.Item3))
                                    {
                                        sb.AppendLine(",");
                                        sb.Append($"          \"target\": \"{t.Item3}\"");
                                    }
                                    lastWasHead = true;
                                }
                                else
                                {
                                    sb.AppendLine(",");
                                    if (lastWasHead)
                                    {
                                        sb.AppendLine("          \"playlist\":[");
                                    }
                                    sb.Append($"            {{\"{t.Item2}\": \"{t.Item3}\"}}");
                                    lastWasHead = false;
                                }
                                notFirst2 = true; 
                            }
                            if (notFirst2)
                            {
                                sb.AppendLine();
                                if (!lastWasHead)
                                {
                                    sb.AppendLine("          ]");
                                }
                                sb.AppendLine("        }");
                                sb.Append("      ]");
                            }
                        }
                        if (missing.Count > 0)
                        {
                            sb.AppendLine(",");
                            var mstr = ProcesMissing(missing);
                            sb.AppendLine($"      \"sourcesMissing\": \"{mstr}\"");
                        }
                        else
                        {
                            sb.AppendLine();
                        }
                        sb.Append("    }");
                    }
                }
                sb.AppendLine();
                sb.AppendLine("  ]");
                sb.AppendLine("}");
                return sb.ToString();
            }

            static void Main(string[] args)
            {
                var inputFile = args.Length > 0? args[0] : @"C:\Users\quanb\OneDrive\Documents\projects\quanbenDigest\reviews\zhulin\medialist\MainWindow.xaml";
                var outputFile = args.Length > 1? args[1] : @"C:\Users\quanb\OneDrive\Documents\projects\quanbenDigest\reviews\zhulin\medialist\mainWindowMedia.json";
                string inputXaml;
                using (var fsIn = new FileStream(inputFile, FileMode.Open))
                using (var sr = new StreamReader(fsIn))
                {
                    inputXaml = sr.ReadToEnd();
                }
                var outputJson = Process(inputXaml);
                using (var fsOut = new FileStream(outputFile, FileMode.Create))
                using (var sw = new StreamWriter(fsOut))
                {
                    sw.Write(outputJson);
                } 
                Console.WriteLine("Conversion completed.");
            }
        }
    }
